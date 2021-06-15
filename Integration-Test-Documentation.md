# _**Integration Test Documentation**_

## **Prerequisites**

Both frontend and backend code should be running in the system. In order to know how to run the codes, please refer to the [User Documentation](https://github.com/amosproj/amos-ss2021-carbon-footprint/wiki/User-Documentation). 

## **Testing Procedure**

`Note:
Make sure that the Colour Schema, Font Style is the same all across the application. 
The page should be scrollable at every level. 
The application is responsive across all the devices.`

* Load the UI http://localhost:3000/

* Login page should be loaded as shown below:
 
[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Tests/01_login.png]]

* Enter login name and password and click on submit.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Tests/02_login_action.png]]

* This redirects to the dashboard as shown below. We can see the login, timestamp, and User Details in the console:

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Tests/03_dashboard.png]]

* Click on the "X" on Sidebar to close it. Once this is done the sidebar should close and the dashboard should be displayed at the screen center.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Tests/04_dashboard_closed_side_bar.png]]

* Click on the "Categories", the dropdown should open as shown here:

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Tests/05-dropdown.png]]

* On clicking the "**Generation**", details of the generation page should be displayed.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Tests/06_Generation.png]]

* On clicking the "**Transmission**", details of the transmission page should be displayed.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Tests/07_transmission.png]]

* On clicking the "**Industrial Applications**", details of the industrial applications page should be displayed.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Tests/08_Industrial_Applications.png]]

* Click on "**Products**" under generation/transmission/industrial applications, the list of products with model names as a drop-down should be loaded. If there are no models for a product, a drop-down should not be displayed.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Tests/09_model.png]]

* Click on "**Services**" under generation/transmission/industrial applications, the list of services with model names as a drop-down should be loaded. If there are no models for a product, a drop-down should not be displayed.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Tests/11_Services.png]]

* Click on "**Solutions**" under generation/transmission/industrial applications, the list of solutions with model names as a drop-down should be loaded. If there are no models for a product, a drop-down should not be displayed.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Tests/10_Solutions.png]]

* On selecting a product and a model, the impact results should be displayed. 

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Tests/12_Details.png]]

* Click on the "X" on Sidebar to close it. Once this is done the sidebar should close and the impact results should be displayed at the screen center. Click on "Add" to compare the two scenarios. Click on "Export PDF" to download the results in PDF format.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Tests/16_details_closed_sidebar.png]]

* Click on "Export PDF" to download the results in PDF format.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Tests/13_Compare.png]]

* Click on the "X" on Sidebar to close it. Once this is done the sidebar should close and the comparison result should be displayed at the screen center. 

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Tests/15_Compare_closed_sidebar.png]]

* Click on logout to exit the application.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Tests/14_Logout.png]]
