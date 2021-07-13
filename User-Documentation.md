- [1 Introduction](#1-introduction)
  * [1.1 Scope and Purpose](#11-scope-and-purpose)
- [2 Process Overview](#2-process-overview)
  * [2.1 Software tools requirements](#21-software-tools-requirements)
  * [2.2 Running the code](#22-running-the-code)
    + [2.2.1 Running Backend code](#221-running-backend-code)
    + [2.2.2 Running Frontend Code](#222-running-frontend-code)
- [3 Workflow](#3-workflow)
  * [3.1 LogIn and LogOut](#31-LogIn-and-LogOut)
  * [3.2 Choose the required Product/Solution/Service from the required category](#32-Choose-the-required-ProductSolutionService-from-the-required-category)
  * [3.3 Visualization of Impact data](#33-Visualization-of-Impact-data)
- [4 Known Error Data Base](#4-Known-Error-Data-Base)



***

# _**1 Introduction**_
## _**1.1 Scope and Purpose**_
Carbon footprint is a research subject that is active in recent years.  The goal of this project is to furnish support to our users by providing a tool for them to visualize their solutions and to help them speed up their business while meeting global challenges such as urbanization, demographic change, climate change, and resource scarcity.

This document helps to run and navigate through the application.


# _**2 Process Overview**_
## _**2.1 Software tools requirements**_

Frontend Tools:
Visual Studio Code
Node.js
npm

Backend Tools:
Visual Studio


## _**2.2 Running the code**_

Import the project code from the GitHub repository:

Source:
HTTPS:
`https://github.com/amosproj/amos-ss2021-carbon-footprint.git`

SSH:
`git@github.com:amosproj/amos-ss2021-carbon-footprint.git`



### _**2.2.1 Running Backend code**_
* In your Visual Studio Installer make sure to install the following packages:

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/RequiredPackages-VSInstaller1.png]]
[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/RequiredPackages-VSInstaller2.png]]
[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/RequiredPackages-VSInstaller3.png]]


* Import the code into the visual studio.
* Double click on the CarbonFootPrintVisualization.sln in the backend folder to extract the backend code.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Backend%20code%20import.png]]

* Right-click on the backend project and click on Manage User secrets. Which opens Secrets.json add the following and save the file.
```
{
"BaseUrl": "https://apps.simapro.com/api/"
"User": "[insert SimaPro User here]"
"Password": "[insert SimaPro password here]"
}
```

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/User%20secrets.png]]

* Run the code on the “IIS Express” server.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Backend%20code%20run.png]]

* Please make also sure, that your NuGet Package settings reflect the following state:

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/NuGet%20Package%20Manager.png]]
[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/NuGet%20Package%20Settings.png]]


### _**2.2.2 Running Frontend Code **_
* Import the code into the visual studio code.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Frontend%20code%20import.png]]

* Open a new terminal

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Frontend%20code%20running.png]]

* run the following commands.
```  
cd frontend
```
```  
yarn
```
```
yarn start
```
This should build the code and open the project in the browser as shown below.

Access the application with the below URL:


`http://127.0.0.1:3000/`


[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Documentation/01_Landing_page.png]]


Once both the frontend and backend codes are running all the functionalities of the website can be accessed.


# _**3 Workflow**_
## _**3.1 LogIn and LogOut**_

* Enter the registered Username and Password to log in to the application.


[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Documentation/02_Login_Page.png]]


* Click on 'Forget Password' to receive a link to reset the password.


[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Documentation/16_ForgotPassword.png]]


At this point in time 'User Login Management' is not implemented. (Work in progress)


* Once the user clicks on login. The User is redirected to the "My Dashboard" page.


[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Documentation/03_My_Dashboard.png]]


* Click on 'Logout' from the Sidebar to log out the user.


[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Documentation/15_Logout.png]]


## _**3.2 Choose the required Product/Solution/Service from the required category.**_
 
* Choose the category of product from the side navigation bar. The Products/Services/Solutions under the chosen category can be selected from here.


[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Documentation/04_Generation.png]]


[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Documentation/05_Transmission.png]]


[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Documentation/06_IndustrialApplications.png]]


[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Documentation/07_Products.png]]


[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Documentation/08_Solutions.png]]


[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Documentation/09_Services.png]]


[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Documentation/10_Search.png]]


## _**3.3 Visualization of Impact data**_

* When a product is chosen by default the calculation results of the baseline scenario of the product will be loaded on the details page. The different scenarios of the chosen product can be compared using the dropdown in the details page. Once the results are received from the backend the data will be displayed on the details page.

(Since there is no calculation data for the baseline scenario. The details page in the below screenshot does not display any data.)

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Documentation/11_Details_page.png]]


**(The details page for another product.)**


[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Documentation/14_DetailsPage_4.png]]


*Click on "Export" to export the calculation result as a .docx file.

  
[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Documentation/12_Details_page_2.png]]


* Click on “Add” to compare the impact results of the two models. Choose the two scenarios that need to be compared from the drop-down.


**(Since there is no calculation data for the baseline scenario. The details page in the below screenshot does not display any data.)**

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Documentation/13_Comparision.png]]


## _**4 Known Error Data Base**_

|S.No|Error|Reason|Work around|
|---|---|---|---|
|1|API call returns an error with status 400| There are no preset calculation settings for the project in SimaPro API.| Contact System administrator to add the data in the SimaPro Application.|
|2|API call returns an error with status 502| Multiple API calls were made to the API before the calculation data for the previous call was returned.| Restart both frontend and backend.|
|3|APi call returns an error with status 401| User credentials are given in the backend User Secrets not correct| Please verify the credentials at the backend.|