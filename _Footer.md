Carbon Footprint Visualization
Software Build and Deployment Document




Revision Control



Version
Author
Changes
Reviewed by
1.0
Mani Anand
Initial Draft


1.0.1
Mani Anand
Added 


1.0.2














Table of Contents
1 Introduction	
2 Project Repository
3 Build Process
4 Debugging
5 Testing
6 CI/CD











Introduction

This document describes how to build and deploy an application to visualize, compare and analyze the impacts such as global warming, ozone layer depletion, acidification, etc that come from the production, use, and end-of-life of a product or service.The carbon footprint is calculated in the application which helps the customers to understand the impacts and risks associated with it.
All the information that is essential to the build and deployment process is unfolded: how to build and verify the various deliverables, library dependencies, how to install and run the software, and the system requirements.












Project Repository

Base Folder : /src
/assets:
 /icons: SVGs icons other assets (i.e. images)
/components:
generic components, or components that will be used by multiple routes i.e.: form components, tables, cards
/hooks: 
every hook should be in this folder, and its name should start with the prefix "use": i.e.: useSidebar, useQuery, etc.
/interface: 
every functionality that handles communication between front-end and back-end i.e.: getting data for the charts, getting products, etc.
/resources:
slugs.js: a list of the routes that will be used in the app
theme.js: an object with the theme structure, colors, typographies.
utilities.js: any utility function, for example "convertSlugToUrl", which is used in conjunction with "history.push" (react router) for redirects and links.


/routes:
We have 2 types of routes, public and private. 
public: are all those that do not require the user to be logged into the app, such as Login, Signup, etc.
private: to access these routes the user must be logged in. Each main section of the application has its own route:
auth (for login, signup, etc)
dashboard
categories
generation, transmission, industrial applications
products, solutions, services
details
settings






Current Dependencies:
react-hook-form
form handling
react-jss
styles
react-router-dom
routing
simple-flexbox
flexbox utility
react-grid-system
page layout
react-apexcharts
pie and column chart
w3.css
styles
axios
frontend and backend connection


Build Process
To setup and start the Frontend
  Clone the current project
 In a CLI navigate to the frontend folder
 Run yarn install to install all used dependencies
  Run yarn start to start the development server
	Setup and start of the Backend is described here
Debugging
        TBD
Testing
         TBD
CI/CD
Currently there is no real deployment planned as this project is a proof-of-concept to show the end-to-end process of the described project.
However, a CI pipeline running implemented tests and building the software to allow fast feedback to the software developers when implementing features is in place.
