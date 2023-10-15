# Introduction
- This project outlines the Software Requirements Specification (SRS) for the IE Bank Application system, filling a documentation gap while incorporating requested enhancements to the current code. The current system needed more essential features, including secure user information storage, a welcoming homepage, the ability to scale more. Diving more deep into the changes and updates, encompassing a user-friendly home page facilitating navigation within the web application, a 'User Acceptance Testing' (UAT) Environment mirroring the production setup, a country field for customer segmentation and editing the users profile, and robust monitoring using Azure Monitor and Application Insights. The integration of GitHub Actions streamlines code management, fostering efficiency and productivity. This project is meant to enhance the IE Bank System by ensuring reliability, simplifying management, introducing new features, optimizing workflows, and addressing existing issues. 

# Constrains
- Many constraints were faced during the entire project; these constraints had a wide range, such as the tools we were supposed to use, the specific languages, and the deployment phase. Our resources are hosted on Microsoft Azure, necessitating adherence to Azure's deployment schemas and cloud-native application best practices. Azure serves as our chosen cloud platform for hosting these resources. GitHub Actions will handle the deployment to Azure Cloud, following a specific format that was initially unfamiliar. The backend uses Python, specifically the Flask Framework, and utilizes a PostgreSQL database for persistent data storage. On the front, Vue.js is employed to create various web pages served to users and manage requests to the backend.

# General System Description
##  System
- The IE Bank application is intentionally structured to be interconnected with various external resources rather than functioning as a individual isolated system. Its design enables seamless interaction with diverse systems, including a PostgreSQL database and the Azure Cloud Platform, among others, allowing for flexibility and integration with multiple sources.

##  System Architecture design
- Flask Application: Flask is the main piece of the back end where it handles HTTP requests.
- Testing: Testing the system using pytest framework in order to perform unit tests.
- Database: The database is a PostgreSQL where it can be interacted through the Flask-SQLAchemy.
- Configuration: The way we did the configuration is through pytest-cov frame work.

##  Release strategy
- The application operates exclusively under a Continuous Integration / Continuous Deployment model through GitHub actions. This streamlined approach ensures that the latest resources are deployed to the Azure cloud by automatically updating Azure resources whenever code changes are pushed. We first began by developing our code and most importantly developing our new functions and features, and after all of that we push our edits. Then we pull the code and verify all the various changes and it finally goes through the testing phase. Finally it goes through the deployment stage where the workflows are built and are deployed to the azure cloud.

## Environments design
- Development environment: We use the development environment to deploy the code to the cloud.
- UAT environment: Enable primary users of the application to assess new features before their implementation in the production environment.
- Local environment: The main obligation is to develop features locally.

# Functional requirements
## The system presently includes the following functionalities:
- Searching for a specific account using their ID.
- Adding a new account to the system.
- Modifying specific user information based on their ID.
- Removing a specific user from the system using their ID.

# Input Validation

# Interface requirements
# Non-functional requirements
## System maintenance and support
# Software modelling
## Use Case and Sequential model
## Class model
##  Database modelling
# Software Quality Assurance (SQA) requirements
## Test plan
