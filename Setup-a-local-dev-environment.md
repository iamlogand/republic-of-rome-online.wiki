### Prerequisites

- You have a GitHub account.
- Git is installed. This can be downloaded here: https://git-scm.com/downloads.
- PostgreSQL 12 is installed. This can be downloaded here: https://www.enterprisedb.com/downloads/postgres-postgresql-downloads.

  - When installing Postgres, you will be prompted to create a password for the `postgres` user. Remember this for later.
- The PostgreSQL server is running.
  - If you have just installed PostgreSQL, the server may not be running.
  - On Windows, you can start the server via the Services program. In the list of local services, find one that has a name beginning with "postgresql" and start it with right click > Start. You can also (optionally) set the system to automatically start this service on startup with right click > Properties then change the "Startup type" to "Automatic".

### Steps

1. Clone this repository onto your local machine.

   - If you're not sure how to do this, here is one way:

     1. Download GitHub Desktop from here: https://desktop.github.com/.
     2. Login to your account in GitHub Desktop.
     3. In your browser, go here: https://github.com/iamlogand/republic-of-rome-online.
     4. Click the "Code" dropdown.
     5. Click "Open with GitHub Desktop" then GitHub Desktop will open with a dialog titled "Clone a repository".
     6. You can (optionally) customise the Local path.
     7. Click "Clone".

2. Create a Python-3.8 virtual environment.
3. Install packages from `requirements.txt`.
4. Set the following environment variables in a `backend/.env` file:
   - `SECRET_KEY`
   - `DEBUG` (set this to `True`)
   - `RDS_DB_NAME`
   - `RDS_USERNAME`
   - `RDS_PASSWORD`
   - `RDS_HOSTNAME`
   - `RDS_PORT`
   - `FRONTEND_ORIGIN` (set this to `http://localhost:3000`)
5. Run `migrate`, `createsuperuser` then `runserver` at `backend/`
6. Set the following environment variable in a `frontend/.env` file:
   - `NEXT_PUBLIC_BACKEND_ORIGIN` (set this to `http://127.0.0.1:8000`)
7. Run `npm i` then `npm run start` at `frontend/`
