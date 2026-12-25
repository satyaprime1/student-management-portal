# Student Management Portal

A Flask application for managing student records with authentication and separate student and authentication route blueprints.

## Application structure

- `app.py` creates the Flask application, loads `Config`, initializes the database and login manager, and registers the route blueprints.
- `models/` contains the database models, including the user model used by Flask-Login.
- `routes/auth_routes.py` contains authentication endpoints.
- `routes/student_routes.py` contains student-management endpoints.
- `decorators.py` contains access-control helpers.
- `extensions.py` centralizes Flask extensions.

## Local setup

1. Create and activate a Python virtual environment.
2. Install the packages listed in `requirements.txt`.
3. Review `config.py` and set a suitable local secret key and database configuration.
4. Run the application with `python app.py`.
5. Open the local Flask address printed in the terminal.

The application creates its database tables when started in the development entry point. Review the development admin-account bootstrap in `app.py` before exposing the application publicly; replace development credentials and disable debug mode for production.

## Development checks

- Test registration, login, and logout.
- Verify that protected student routes reject unauthenticated requests.
- Verify that admin-only actions reject ordinary users.
- Check that student records cannot be accessed or changed by unauthorized accounts.
- Keep real credentials and local database files out of version control.
