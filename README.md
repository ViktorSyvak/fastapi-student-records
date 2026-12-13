# FastAPI Student Records

Building a simple Student Records API with Python and FastAPI, supporting create, read, update and delete operations.

## Features

- Create student records
- View all students
- View a student by ID
- Update student records
- Delete student records
- Data validation with Pydantic
- Interactive API documentation with Swagger UI
- Persistent student records using SQLite
- Input validation for student data using Pydantic
- Filter students by course, year and minimum grade
- Structured API responses using Pydantic response models
- Improved HTTP status codes for create and delete operations
- Automated API testing with pytest
- Separate in-memory SQLite database for automated tests
- Modular FastAPI project structure
- Separate routers, schemas, database configuration and models 
- User registration and login
- Password hashing 
- JWT-based authentication
- Administrator access controls
- Protected student create, update and delete endpoints
- Retrieve authenticated user information

## Technologies Used

- Python
- FastAPI
- Pydantic
- Uvicorn
- SQLite
- SQLAlchemy
- pytest
- PyJWT
- pwdlib
- OAuth2

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API home |
| GET | `/students` | Get all students |
| GET | `/students/{student_id}` | Get a student by ID |
| POST | `/students` | Create a student |
| PUT | `/students/{student_id}` | Update a student |
| DELETE | `/students/{student_id}` | Delete a student |
| POST | `/auth/register` | Register a new user |
| POST | `/auth/login` | Authenticate and obtain an access token |
| GET | `/auth/me` | Retrieve authenticated user information |

## Run Locally

Create a virtual environment:

```bash
python3 -m venv .venv
```

Activate the virtual environment:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Generate a secret key for JWT authentication:

```bash 
export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')"
```
The SECRET_KEY environment variable must be configured before starting the application or running the automated tests.


Run the API:

```bash
fastapi dev main.py
```

Open the interactive API documentation at:

http://127.0.0.1:8000/docs


## Current Version

Version 8 introduces user authentication and administrator access controls to the Student Records API.

### Version 8 Improvements

- User registration and login
- Password hashing and verification 
- JWT access token generation
- Authentication of protected API endpoints
- Administrator-only student write operations
- Updated automated tests for authentication and authorization 

### Project Structure 

- `main.py` - FastAPI application setup
- `database.py` - Database connection and session management
- `models.py` - SQLAlchemy database models
- `schemas.py` - Pydantic request and response schemas
- `auth.py` - Authentication and authorization logic
- `routers/students.py` - Student API routes
- `routers/auth.py` - User authentication routes
- `tests/test_main.py` - Automated pytest tests

The refactor improves maintainability and makes the project easier to extend.

Run the tests with:

```bash
python -m pytest -v
```

All 11 automated tests passed during local testing.

## Version History

- v1.0.0 - In-memory student records using a Python dictionary
- v2.0.0 - Persistent storage using SQLite and SQLAlchemy
- v3.0.0 - Student input validation using Pydantic
- v4.0.0 - Student filtering using FastAPI query parameters
- v5.0.0 - Response models and improved HTTP status codes
- v6.0.0 - Automated API testing with pytest
- v7.0.0 - Refactored project into a modular FastAPI structure
- v8.0.0 - JWT authentication and administrator access controls