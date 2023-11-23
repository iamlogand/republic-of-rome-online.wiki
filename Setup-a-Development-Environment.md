_If you attempted/completed these steps and you have any questions or feedback, please contact me at iamlogandavidson@gmail.com._

### Operating system

This guide is mainly aimed at Windows users, but the frontend and backend apps both run on Linux systems in production, so getting it running on UNIX systems like Linux or macOS should be pretty straightforward.

### Visual Studio Code

The project contains a Visual Studio Code workspace file called `roronline.code-workspace`. If you use VS Code as your editor, I recommend opening the project via the workspace rather than the folder.

# How to setup a new local development environment

## Prerequisites

- Git is installed. This can be downloaded here: https://git-scm.com/downloads.

- Node is installed. This can be downloaded here: https://nodejs.org/en/download.

- Docker is installed. This can be downloaded here: https://docs.docker.com/get-docker/.

- Python 3.11 is installed. This is the Python version that is used in production and it's recommended that you use the same version of the language in development. At the time of writing, the latest release of Python 3.11 is 3.11.4, which can be downloaded here: https://www.python.org/downloads/release/python-3114/.

- PostgreSQL 12 is installed. This can be downloaded here: https://www.enterprisedb.com/downloads/postgres-postgresql-downloads.

  - When installing Postgres, you will be prompted to create a password for the `postgres` superuser. Remember this for later.

## Steps

1. Clone this repository.

   - If you're not sure how to do this, here is one way:

     1. Download GitHub Desktop from here: https://desktop.github.com/.
     2. Sign in to your account in GitHub Desktop.
     2. Follow this guide: https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository.

#### Backend

2. Create a Python 3.11 virtual environment called `env` in the backend folder.

   - This can be done by opening a terminal or command prompt in the backend folder and executing this command. Remember to replace `C:\Python\Python38\python` with the correct path to your Python 3.11 executable.

     ```
     C:\Python\Python38\python -m venv env
     ```

3. Activate the virtual environment.

   - Now that you've created a Python virtual environment, you must understand how to activate and deactivate it. To execute any Python commands in this project you will need to do so within the virtual environment. This guide covers activation and deactivation of the virtual environment: https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/.

   - Remember to always activate your virtual environment in the backend folder. This is where you will execute all your Python commands.

     **From here on out, every time this guide instructs you to enter a command starting with `python` or `pip`, it is implied that you should enter the command in the activated virtual environment in the backend folder.**

   - Ensure that your virtual environment is using the correct version of Python by entering this command. The command should return `Python 3.11.4`.

     ```
     python --version
     ```

4. Update pip using this command.

     ```
     python -m pip install --upgrade pip
     ```

5. Install packages from `requirements.txt` using this command.

     ```
     pip install -r requirements.txt
     ```

6. In the backend folder, create a new file called `.env` with this content.

   ```
   SECRET_KEY=abc123
   FRONTEND_ORIGIN=http://localhost:3000
   RDS_NAME=postgres
   RDS_USERNAME=postgres
   RDS_PASSWORD=password
   RDS_HOSTNAME=localhost
   RDS_PORT=5432
   REDIS_HOSTNAME=127.0.0.1
   DEBUG=True
   ```

   - Remember to replace `password` with the password you created for the `postgres` superuser during PostgreSQL installation.

7. Ensure that the PostgreSQL server (a background service) is running.

   - If you have just installed PostgreSQL, the server may not be running.

   - On Windows, you can use Services.msc to check which services are running, manually start the server and configure automatic startup behaviour. Look for the service whose name begins with "postgresql". This guide covers basic usage: https://www.thewindowsclub.com/open-windows-services

8. Syncronize the database with Django's models and migrations using this command.

   ```
   python manage.py migrate
   ```

9. Create an application superuser with this command.

   ```
   python manage.py createsuperuser
   ```

   - You will need to provide a username and password. The email address is optional.

10. Start a Redis instance inside a docker container using this command.

    ```
    docker run -p 6379:6379 -d redis:5
    ```

11. Start the backend development server using this command.

    ```
    python manage.py runserver
    ```

    - Ensure that the backend server is running by visiting http://127.0.0.1:8000. If you are able to access the web browsable API and the Django admin portal, that means you have successfully setup up the backend.

#### Frontend

12. Now in the frontend folder, create a file called `.env.local` with this content.

    ```
    NEXT_PUBLIC_API_URL=http://127.0.0.1:8000/api/
    NEXT_PUBLIC_WS_URL=ws://127.0.0.1:8000/ws/
    ```

13. Install packages and start the frontend server using npm.

    - In the frontend folder, open a terminal or command prompt and enter these commands. The first command installs required packages and the second command starts the frontend development server.

      ```
      npm install
      ```
      ```
      npm run dev
      ```

    - Ensure that the frontend server is running by visiting http://localhost:3000. Login in using the credentials you provided in step 9. If that works, congratulations! You have successfully set up the Republic of Rome frontend and backend development servers on your local machine!

# How to update an existing local development environment

## Prerequisites

- The steps in "How to setup a new local development environment" have been completed previously.

- The Python virtual environment has been upgraded to use the version of Python specified above.

- Environment variable names and values are up to date.

## Steps

1. Update the backend by executing these commands in the backend folder, using the Python virtual environment.

   - Install packages from `requirements.txt` using this command. 

     ```
     pip install -r requirements.txt
     ```

   - Syncronize the database with Django's models and migrations using this command. 

     ```
     python manage.py migrate
     ```

2. Update the frontend by executing this command in the frontend folder.

   ```
   npm install
   ```