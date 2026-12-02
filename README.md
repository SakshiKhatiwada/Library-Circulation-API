# Library-Circulation-API

A RESTful backend application built with **FastAPI**, **SQLModel** and Python. It provides endpoints for managing books in the library system

## Features

- CRUD operations for books
- CRUD operations for loan
- loan depends on book id.
- Query parameters are supported

## Requirements

- Python 3.12 or a compatible Python version
- pip
- Git
- Postgres for the default local setup, additionally SQLite, or a database supported by the configured SQLModel/SQLAlchemy driver

## 1. Clone the repository

```bash
git clone https://github.com/SakshiKhatiwada/Library-Circulation-API.git
cd Library-Circulation-API
```

## 2. Create and activate a virtual environment

Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows PowerShell:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

## 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 4. Configure environment variables

Create a `.env` file in the project root. Do not commit this file.

Example for a local Postgres database:

```env
DB_URL=postgresql+psycopg://postgres:<your_password>127.0.0.1:5432/<your_db_name>
USE_TEST_DB=False
```

## Database configuration

### Postgres (default local development setup)

```env
DB_URL=postgresql+psycopg://postgres:<your_password>127.0.0.1:5432/<your_db_name>
```
### SQLite
```env
DB_URL=sqlite:///../<your_db_name>.db
```


## Start the API

From the repository root, with the virtual environment activated:

```bash
uvicorn app.main:app --reload
```

or 

```bash
fastapi dev
```

The local API should be available at:

- API base: `http://127.0.0.1:8000`
- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`


## Project structure

The relevant structure is expected to resemble:

```text
Library-Circulation-API/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── routers/
│   ├── utils/
│   ├── config.py
│   ├── db.py
│   ├── main.py
│   └── schemas.py
├── screenshots/
├── .env
├── .env.example
├── .gitignore
├── README.md
└── requirements.txt
```
Additionally,

```text
├── routers/
│   ├── __init__.py
│   ├── books.py
│   └── loan.py
```

```text
├── utils/
│   ├── __init__.py
│   ├── books.py
│   └── loan.py
```

## API Usage Examples

### Books

```http
GET /books
```

Example URL:

```text
http://127.0.0.1:8000/books
```

#### Retrieve a book by ID

```http
GET /books/1
```

Replace `1` with the ID of the task you want to retrieve.

#### Create a book

```json
{
  "title": "string",
  "author": "string",
  "category": "string",
  "total_copies": 1
}
```

Submit the JSON using the `POST` endpoint shown in Swagger UI. The actual accepted fields must match your request schema.

####  Update a book

A partial update using `PATCH` looks like:

```http
PATCH /books/1
```

Example request body:

```json
{
  "title": "string",
  "author": "string",
  "category": "string"
}

```

#### Delete a book

```http
DELETE /books/1
```

Replace `1` with the relevant task ID.

#### Retrieve a books report summary

```http
GET /books/summary
```

```json
{
  "total_books": 2,
  "total_copies": 2,
  "available_copies": 0,
  "active_loans": 0
}
```

The values above are illustrative, not actual application data.


### Loan

```http
GET /loans
```

Example URL:

```text
http://127.0.0.1:8000/loans
```

#### Create a loan

```json
{
  "book_id": 0,
  "borrower_name": "string"
}
```

####  Update a loan return status

```http
PATCH /loans/1/return
```

Example response body:

```json
{
  "book_id": 8,
  "is_returned": true,
  "id": 5,
  "borrower_name": "string"
}

```

## 9. Query Parameters

Query parameters allow clients to filter, search, and categorize results without creating separate endpoints for every combination.

For example:

```text
GET /books?search='book_name'&category='book_category'0&available_only=true
```

The following parameters correspond to the query schema, if connected to the endpoint.

| Parameter | Purpose | Example |
|---|---|---|
| `search` | Filter by words in title | `priority="principle"` |
| `category` | Book Category in the database | `category="python"` |
| `available_only` | Whether to return all books or available books only | `available_only=true` |
| `active_only` |  Whether to return all loans or active loans only | `active_only=true`  |