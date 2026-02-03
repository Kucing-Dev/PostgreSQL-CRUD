# PostgreSQL CRUD Todo API (Actix-Web + SQLx)

A simple, production-style REST API built with **Rust**, **Actix-Web**, and **PostgreSQL** using **SQLx**. This project demonstrates full **CRUD** (Create, Read, Update, Delete) operations for a Todo application with a real relational database.

---

## ✨ Features. 

* RESTful API using **Actix-Web**
* PostgreSQL database with **SQLx** connection pooling (`PgPool`)
* Secure parameterized queries (prevents SQL injection)
* Environment-based configuration with `.env`
* Full CRUD endpoints for Todo items

---

## 🛠 Tech Stack

* **Rust**
* **Actix-Web 4** – Web framework
* **SQLx 0.7** – Async SQL toolkit
* **PostgreSQL 15** – Database
* **Tokio** – Async runtime
* **dotenvy** – Environment variables
* **Serde** – JSON serialization/deserialization

---

## 📁 Project Structure

```
.
├── Cargo.toml
├── .env
└── src
    └── main.rs
```

---

## ⚙️ Prerequisites

* Rust (stable)
* PostgreSQL running locally
* Database created: `todo_db`

---

## 🔐 Environment Configuration

Create a `.env` file in the project root:

```env
DATABASE_URL=postgres://postgres:postgres@localhost/todo_db
```

> Update the username/password if your PostgreSQL credentials are different.

---

## 🗄️ Database Schema

Initialize the database by running the following SQL:

```sql
CREATE TABLE IF NOT EXISTS todos (
    id SERIAL PRIMARY KEY,
    title TEXT NOT NULL,
    completed BOOLEAN NOT NULL DEFAULT FALSE
);
```

---

## 🚀 Running the App

```bash
cargo run
```

When successful, the server will start at:

```
http://127.0.0.1:8080
```

---

## 📌 API Endpoints

### ➕ Add a Todo

```bash
curl -X POST -H "Content-Type: application/json" \
-d '{"title": "Learn Actix + SQLx"}' http://localhost:8080/todos
```

### 📄 List Todos

```bash
curl http://localhost:8080/todos
```

### 🔄 Update Todo (mark as completed)

```bash
curl -X PUT -H "Content-Type: application/json" \
-d '{"completed": true}' http://localhost:8080/todos/1
```

### 🗑️ Delete Todo

```bash
curl -X DELETE http://localhost:8080/todos/1
```

---

## ✅ Example Response

```json
[
  {
    "id": 1,
    "title": "Learn Actix + SQLx",
    "completed": false
  }
]
```

---

## 📸 Screenshot

The API was tested successfully using `curl`, showing full CRUD functionality (see project screenshot).

---

## 🧠 Key Concepts

* **PgPool** for efficient database connections
* Async handlers with Actix-Web
* Safe SQL queries using `.bind()`
* Real-world backend structure suitable for scaling

---

## 📄 License

This project is for learning and demonstration purposes.

---

Happy hacking 🚀
