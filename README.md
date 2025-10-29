# Job-portal
Record
import sqlite3

# DB connection
def get_connection():
    return sqlite3.connect("job_portal.db")

# Create tables if not exist
def create_tables():
    conn = get_connection()
    cursor = conn.cursor()
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            username TEXT UNIQUE,
            password TEXT
        )
    ''')
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS jobs (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT,
            description TEXT,
            company TEXT,
            posted_by INTEGER,
            FOREIGN KEY (posted_by) REFERENCES users(id)
        )
    ''')
    conn.commit()
    conn.close()

# Signup
def signup():
    username = input("Enter username: ")
    password = input("Enter password: ")

    conn = get_connection()
    cursor = conn.cursor()
    try:
        cursor.execute("INSERT INTO users (username, password) VALUES (?, ?)", (username, password))
        conn.commit()
        print("Signup successful!")
    except sqlite3.IntegrityError:
        print("Username already exists.")
    conn.close()

# Login
def login():
    username = input("Username: ")
    password = input("Password: ")

    conn = get_connection()
    cursor = conn.cursor()
    cursor.execute("SELECT id FROM users WHERE username=? AND password=?", (username, password))
    user = cursor.fetchone()
    conn.close()

    if user:
        print("Login successful!")
        return user[0]
    else:
        print("Invalid credentials.")
        return None

# Post Job
def post_job(user_id):
    title = input("Job Title: ")
    description = input("Description: ")
    company = input("Company Name: ")

    conn = get_connection()
    cursor = conn.cursor()
    cursor.execute("INSERT INTO jobs (title, description, company, posted_by) VALUES (?, ?, ?, ?)",
                   (title, description, company, user_id))
    conn.commit()
    conn.close()
    print("Job posted successfully.")

# View Jobs
def view_jobs():
    conn = get_connection()
    cursor = conn.cursor()
    cursor.execute("SELECT jobs.id, title, company, username FROM jobs JOIN users ON jobs.posted_by = users.id")
    jobs = cursor.fetchall()
    conn.close()

    if not jobs:
        print("No jobs posted yet.")
    else:
        for job in jobs:
            print(f"[{job[0]}] {job[1]} at {job[2]} (Posted by {job[3]})")

# Main Menu
def main():
    create_tables()
    while True:
        print("\n--- Job Portal ---")
        print("1. Signup")
        print("2. Login")
        print("3. View Jobs")
        print("4. Exit")

        choice = input("Choose option: ")
        if choice == "1":
            signup()
        elif choice == "2":
            user_id = login()
            if user_id:
                while True:
                    print("\n1. Post Job\n2. View Jobs\n3. Logout")
                    sub_choice = input("Select option: ")
                    if sub_choice == "1":
                        post_job(user_id)
                    elif sub_choice == "2":
                        view_jobs()
                    elif sub_choice == "3":
                        break
                    else:
                        print("Invalid choice.")
        elif choice == "3":
            view_jobs()
        elif choice == "4":
            print("Goodbye!")
            break
        else:
            print("Invalid option.")

if __name__ == "__main__":
    main()
