# Mergington High School Activities API

A super simple FastAPI application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- Administrator-only activity registration and unregistration
- Confirmation before unregistering a student
- Server-side audit logging for activity changes

## Getting Started

1. Install the dependencies:

   ```
   pip install fastapi uvicorn
   ```

2. Configure administrator credentials in the environment:

   ```
   export ADMIN_USERNAME=teacher
   export ADMIN_PASSWORD='use-a-strong-secret'
   ```

   Do not commit credentials to the repository. Configure these variables in
   the deployment environment and serve the application over HTTPS outside
   local development.

   In the browser, expand **Administrator access** to provide these credentials
   for activity changes. They are held only in page memory and can be cleared
   with **Sign Out**.

3. Run the application:

   ```
   python app.py
   ```

4. Open your browser and go to:
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

## API Endpoints

| Method | Endpoint                                                             | Description                                                         |
| ------ | -------------------------------------------------------------------- | ------------------------------------------------------------------- |
| GET    | `/activities`                                                        | Get all activities with their details and current participant count |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu`    | Register a student (administrator authentication required)          |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Unregister a student (administrator authentication required)        |

Mutation requests use HTTP Basic authentication with `ADMIN_USERNAME` and
`ADMIN_PASSWORD`. Successful registrations and unregistrations are recorded in
the application server log with the authenticated actor and timestamp.

## Data Model

The application uses a simple data model with meaningful identifiers:

1. **Activities** - Uses activity name as identifier:

   - Description
   - Schedule
   - Maximum number of participants allowed
   - List of student emails who are signed up

2. **Students** - Uses email as identifier:
   - Name
   - Grade level

All data is stored in memory, which means data will be reset when the server restarts.
