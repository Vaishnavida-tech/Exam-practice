# backend_fin.py
# This file handles all database operations for the Finance Tracker application.

import psycopg2
from psycopg2 import sql
import pandas as pd
from datetime import datetime
import uuid

# IMPORTANT: Replace these with your actual PostgreSQL database credentials.
# The database table 'transactions' must be created first using the provided SQL schema.
DB_HOST = "localhost"
DB_NAME = "Exam practice"
DB_USER = "postgres"
DB_PASS = "Vaishnavi"

def get_db_connection():
    """Establishes and returns a connection to the PostgreSQL database."""
    conn = None
    try:
        conn = psycopg2.connect(
            host=DB_HOST,
            database=DB_NAME,
            user=DB_USER,
            password=DB_PASS
        )
        print("Database connection successful.")
        return conn
    except psycopg2.OperationalError as e:
        print(f"Error connecting to database: {e}")
        return None

def create_transactions_table():
    """Creates the 'transactions' table if it does not exist."""
    conn = get_db_connection()
    if conn is None:
        return
    
    cur = conn.cursor()
    try:
        cur.execute("""
            CREATE TABLE IF NOT EXISTS transactions (
                transaction_id VARCHAR(255) PRIMARY KEY,
                transaction_date DATE NOT NULL,
                description TEXT,
                amount DECIMAL(10, 2) NOT NULL,
                type VARCHAR(20) -- 'Revenue' or 'Expense'
            );
        """)
        conn.commit()
        print("Transactions table ensured to exist.")
    except (Exception, psycopg2.DatabaseError) as error:
        print(f"Error while creating table: {error}")
    finally:
        if conn:
            cur.close()
            conn.close()

# CRUD Operations

def add_transaction(transaction_date, description, amount, type):
    """
    Adds a new transaction to the database.
    
    Args:
        transaction_date (date): The date of the transaction.
        description (str): A brief description of the transaction.
        amount (float): The monetary value of the transaction.
        type (str): The type of transaction, 'Revenue' or 'Expense'.
    """
    conn = get_db_connection()
    if conn is None:
        return False
    
    cur = conn.cursor()
    try:
        transaction_id = str(uuid.uuid4())
        cur.execute("""
            INSERT INTO transactions (transaction_id, transaction_date, description, amount, type)
            VALUES (%s, %s, %s, %s, %s);
        """, (transaction_id, transaction_date, description, amount, type))
        conn.commit()
        return True
    except (Exception, psycopg2.DatabaseError) as error:
        print(f"Error adding transaction: {error}")
        conn.rollback()
        return False
    finally:
        if conn:
            cur.close()
            conn.close()

def get_transactions(transaction_type=None, sort_by=None, order='DESC'):
    """
    Reads all transactions from the database with optional filtering and sorting.

    Args:
        transaction_type (str, optional): Filters by 'Revenue' or 'Expense'.
        sort_by (str, optional): Column to sort by ('amount' or 'transaction_date').
        order (str, optional): Sort order ('ASC' or 'DESC').

    Returns:
        pd.DataFrame: A DataFrame of transactions.
    """
    conn = get_db_connection()
    if conn is None:
        return pd.DataFrame()

    cur = conn.cursor()
    try:
        query = "SELECT transaction_id, transaction_date, description, amount, type FROM transactions"
        params = []
        
        if transaction_type and transaction_type != 'All':
            query += " WHERE type = %s"
            params.append(transaction_type)
        
        if sort_by in ['amount', 'transaction_date']:
            # Using sql.Identifier for safe column name injection
            query_parts = [sql.SQL(query)]
            query_parts.append(sql.SQL("ORDER BY"))
            query_parts.append(sql.Identifier(sort_by))
            query_parts.append(sql.SQL(order))
            
            # Using psycopg2.sql.SQL to safely compose the query
            combined_query = sql.SQL(" ").join(query_parts)
            cur.execute(combined_query, params)
        else:
            cur.execute(query, params)

        rows = cur.fetchall()
        columns = [desc[0] for desc in cur.description]
        df = pd.DataFrame(rows, columns=columns)
        return df
    except (Exception, psycopg2.DatabaseError) as error:
        print(f"Error fetching transactions: {error}")
        return pd.DataFrame()
    finally:
        if conn:
            cur.close()
            conn.close()

def update_transaction(transaction_id, transaction_date, description, amount, type):
    """Updates an existing transaction by ID."""
    conn = get_db_connection()
    if conn is None:
        return False
    
    cur = conn.cursor()
    try:
        cur.execute("""
            UPDATE transactions
            SET transaction_date = %s, description = %s, amount = %s, type = %s
            WHERE transaction_id = %s;
        """, (transaction_date, description, amount, type, transaction_id))
        conn.commit()
        return True
    except (Exception, psycopg2.DatabaseError) as error:
        print(f"Error updating transaction: {error}")
        conn.rollback()
        return False
    finally:
        if conn:
            cur.close()
            conn.close()

def delete_transaction(transaction_id):
    """Deletes a transaction by ID."""
    conn = get_db_connection()
    if conn is None:
        return False
        
    cur = conn.cursor()
    try:
        cur.execute("DELETE FROM transactions WHERE transaction_id = %s;", (transaction_id,))
        conn.commit()
        return True
    except (Exception, psycopg2.DatabaseError) as error:
        print(f"Error deleting transaction: {error}")
        conn.rollback()
        return False
    finally:
        if conn:
            cur.close()
            conn.close()

# Business Insights Aggregations

def get_business_insights():
    """
    Calculates and returns key business metrics.

    Returns:
        dict: A dictionary containing 'total_count', 'total_revenue', 
              'total_expense', and 'net_income'.
    """
    conn = get_db_connection()
    if conn is None:
        return {'total_count': 0, 'total_revenue': 0, 'total_expense': 0, 'net_income': 0}
        
    cur = conn.cursor()
    try:
        # Get total count of all transactions
        cur.execute("SELECT COUNT(*) FROM transactions;")
        total_count = cur.fetchone()[0]

        # Get total sum of revenue
        cur.execute("SELECT COALESCE(SUM(amount), 0) FROM transactions WHERE type = 'Revenue';")
        total_revenue = cur.fetchone()[0]

        # Get total sum of expenses
        cur.execute("SELECT COALESCE(SUM(amount), 0) FROM transactions WHERE type = 'Expense';")
        total_expense = cur.fetchone()[0]

        # Calculate net income
        net_income = total_revenue - total_expense

        return {
            'total_count': total_count,
            'total_revenue': total_revenue,
            'total_expense': total_expense,
            'net_income': net_income
        }
    except (Exception, psycopg2.DatabaseError) as error:
        print(f"Error fetching business insights: {error}")
        return {'total_count': 0, 'total_revenue': 0, 'total_expense': 0, 'net_income': 0}
    finally:
        if conn:
            cur.close()
            conn.close()

if __name__ == '__main__':
    # This block is for testing purposes.
    # It will create the table when run directly.
    create_transactions_table()
    print("Backend initialization complete. Ready to connect.")
# Exam-practice
