# Carbon Footprint Visualization
## Software Build and Deployment Document

# Introduction

This document describes how to build and deploy an application to visualize, compare and analyze the impacts such as global warming, ozone layer depletion, acidification, etc that come from the production, use, and end-of-life of a product or service. The carbon footprint is calculated in the application which helps the customers to understand the impacts and risks associated with it.
All the information that is essential to the build and deployment process is unfolded: how to build and verify the various deliverables, library dependencies, how to install and run the software, and the system requirements.


# Project Repository

[Project Readme.md](https://github.com/amosproj/amos-ss2021-carbon-footprint#readme)

# Current Dependencies:

[Project Readme.md](https://github.com/amosproj/amos-ss2021-carbon-footprint#readme)


# Build Process
## To setup and start the Frontend
  * Clone the current project
  * In a CLI navigate to the frontend folder
  * Run yarn install to install all used dependencies
  * Run yarn start to start the development server

## Setup and start of the Backend 
 - It is recommended to launch the backend in Visual Studio via IIS Express. The launch settings can be found in the launchSettings.json file in the [/Properties](/backend/backend/properties) folder.
- The launch settings specify the base URL for the REST-API of the backend. Currently these are "http://localhost:16294" (without SSL) and "https://localhost:44323" (with SSL).
These are determined by the key/value pairs with the keys "applicationUrl" and "sslPort" in the launchSettings.json
- The route of the proxy is determined in the Route annotation in the SimaProController.cs file. Currently the full URLs of the backend proxy for the SimaPro API is "https://localhost:44323/SimaPro/api".
- Once the Solution is running you can send requests to it via Postman, or use it to proxy incoming requests from the frontend. 


## Debugging
        TBD
## Testing
Frontend:TBD
Backend: Existing unit tests can be found, modified, and via the Test Project.

## CI/CD
Frontend:
Currently, there is no real deployment planned as this project is a proof-of-concept to show the end-to-end process of the described project.
However, a CI pipeline running implemented tests and building the software to allow fast feedback to the software developers when implementing features is in place.

Backend:
- The CI pipeline for the backend is configured in Github Actions as "Backend CI".
- The CI pipeline will execute the unit tests from the Test Project.
