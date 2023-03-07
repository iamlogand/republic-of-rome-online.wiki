How to setup a local development environment:

1. Clone this repository
2. Create a Python-3.8 virtual environment
3. Install packages from `requirements.txt`
4. Install Postgres-12
5. Initialize the database by opening pgAdmin
6. Set the following environment variables in a `backend/.env` file:
   - `SECRET_KEY`
   - `DEBUG` (set this to `True`)
   - `RDS_DB_NAME`
   - `RDS_USERNAME`
   - `RDS_PASSWORD`
   - `RDS_HOSTNAME`
   - `RDS_PORT`
   - `FRONTEND_ORIGIN` (set this to `http://localhost:3000`)
7. Run `migrate`, `createsuperuser` then `runserver` at `backend/`
8. Set the following environment variable in a `frontend/.env` file:
   - `REACT_APP_BACKEND_ORIGIN` (set this to `http://127.0.0.1:8000`)
10. Run `npm i` then `npm run start` at `frontend/`
