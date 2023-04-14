This guide is mainly aimed at Windows users, but the app runs on a Linux system in production, so it should be just as easy to get it running on Linux or macOS.

### Prerequisites

- Git is installed. This can be downloaded here: https://git-scm.com/downloads.

- Python 3.8 is installed. This is the Python version that is used in production and it's recommended that you use the same version of the language in development. The latest version of 3.8 that was released with installers is 3.8.10, which can be downloaded here: https://www.python.org/downloads/release/python-3810/

- PostgreSQL 12 is installed. This can be downloaded here: https://www.enterprisedb.com/downloads/postgres-postgresql-downloads.

  - When installing Postgres, you will be prompted to create a password for the `postgres` user. Remember this for later.

### Steps

1. Clone this repository.

   - If you're not sure how to do this, here is one way:

     1. Download GitHub Desktop from here: https://desktop.github.com/.
     2. Sign in to your account in GitHub Desktop.
     2. Follow this guide: https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository.

2. Create a Python 3.8 virtual environment.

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

5. Ensure that the PostgreSQL server (a background service) is running.

   - If you have just installed PostgreSQL, the server may not be running.
   - On Windows, you can use Services.msc to check which services are running, manually start the server and configure automatic startup behaviour. Look for the service whose name begins with "postgresql". This guide covers basic usage: https://www.thewindowsclub.com/open-windows-services

6. Run `migrate`, `createsuperuser` then `runserver` at `backend/`

7. Set the following environment variable in a `frontend/.env` file:
   - `NEXT_PUBLIC_BACKEND_ORIGIN` (set this to `http://127.0.0.1:8000`)

8. Run `npm i` then `npm run start` at `frontend/`
