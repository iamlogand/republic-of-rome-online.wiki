_Republic of Rome Online_ is a website that comprises a frontend and a backend.

### Frontend
The frontend is a single-page React application stored in the 'frontend' folder within the same GitHub repository as the backend. It is continuously deployed to the AWS Amplify hosting environment whenever changes are made to the 'frontend' folder in the main branch of the repository.

### Backend
The backend is a Django application stored in the 'backend' folder within the same GitHub repository as the frontend. It is primarily used as a REST framework API and hosted on AWS Elastic Beanstalk. The backend deployment is triggered by changes made to the 'backend' folder in the main branch of the repository and is carried out using a GitHub action.

The Django application has no frontend of its own, except for the Django admin portal, which is hosted at [api.roronline.com/admin](https://api.roronline.com/admin). The API itself is hosted at [api.roronline.com/rorapp/api](https://api.roronline.com/rorapp/api). The backend uses the 'api' subdomain, while the frontend uses the 'www' subdomain.