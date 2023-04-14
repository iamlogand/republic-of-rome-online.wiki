### Frontend
The frontend is a Next.js React application stored in the 'frontend' folder within the same GitHub repository as the backend. It is continuously deployed to the AWS Amplify hosting environment whenever changes are made to the 'frontend' folder in the main branch of the repository. Amplify is responsible for the deployment of the frontend, unlike the backend that uses a GitHub action.

### Backend
The backend is a Django application stored in the 'backend' folder within the same GitHub repository as the frontend. Hosted on AWS Elastic Beanstalk, deployment is triggered by changes made to the 'backend' folder in the main branch. Unlike the frontend, backend deployment is performed by a GitHub action.

The backend Django application runs in a Python virtual environment that is served by an NGINX web server. This application is primarily used as a REST framework API to facilitate systematic interaction between clients and the database.

The Django admin portal is hosted at [api.roronline.com/admin](https://api.roronline.com/admin) and the web browsable API is hosted at [api.roronline.com/rorapp/api](https://api.roronline.com/rorapp/api). The backend uses the 'api' subdomain, while the frontend uses the 'www' subdomain.