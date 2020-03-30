# Introduction: 
We have built an uber style hailing app for the specific organization to provide convenient transportation for their customers. App should allow patrons to request a pickup. As soon as a request is sent with the location, the driver of the nearest shuttle will be notified of the pickup location. Once the driver accepts the pickup, it will automatically route the driver to the patron’s location with the least distance and time option. 

**Highlights and Value additions:**
1. Created web application to electronically create organization admins, drivers and shuttles with validations.

1. A mobile which will allow patrons to request for pick and view the Estimated time of arrival.

1. Identifying and allocating least ETA shuttle to patron with respect to driver approval.

1. Approve or Reject the request.

1. Automatically routing the driver to the patron’s location with the least distance and time option with a real time tracking of shuttle location.

1. Web application of organization admin to view their specific organization’s drop off and pick ups information.

1. Run-on both Android and IOS.



**Our application is divided into 2 parts**
### 1. Web-based admin application that can be used for:


**Below type of users can log in to their respective tasks**
* App owner 
* Organizations Admin

**Manage Organizations and Admins**
* Add new “Line of Business” (Organization)
* Create an account for Organization Admin
* View lists of Line Of Business and their specific admins

**Manage Drivers and Shuttles**
* Add Drivers to their organization and assign a shuttle to them
* Add Shuttles and their specific driver
* View list of Drivers and Shuttles
* Dashboard to track drop-off and pickup requests in real-time


### 2. A cross-platform mobile app for:
**Patron can create an account.**
* Login and select source and destination-specific to the organization they belong to
* Able to view all the nearest shuttles
* Book a ride and view estimated time of arrival

**Shuttle Drive can login to the account created by Org. Admin.**
* Login and view the nearest requests
* Accept or Reject the booking requests
* Automatically routed to the patron’s location with the least distance and time option with a real time tracking of shuttle location

# Prerequisites/Technologies used to build our project:
* **Any IDE:** We are using WebStorm which assists us to use most popular frameworks.
* **Node.js:** Included into development environment. Required versions: 8x or 10x.
* **Expressjs :** helped us to rapid development of node based web and mobile applications.
* **npm:** It’s a registry used to manage dependencies for node.js.
* **Angular:** Installed Angular CLI globally using npm commands. 
* **Mongo DB:** a NoSQL database system
* **Mobile Vision Api:** The recognizer present in this api will determines the actual text in each block and segments it into lines and words in real-time, on device.
* **Google Map Api:** Google Map API is used to add new owned parking lots by drawing rectangle on google map and adding in system. Also, it is used to manage the lots by marking on Map.
* **Android SDK:** It is an open source and Linux-based operating system for android mobile applications.
* **Deployment:** We have deployed Node api at AWS and the end points are



# Web Screenshots

### Login as an Application Owner

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/WebScreenshots/loginblankpage.JPG)

### Add and View Organization Admin

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/WebScreenshots/addorganizationadmin.JPG)

### Add and View Organization

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/WebScreenshots/addorganization.JPG)

### Organization Admin Login

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/WebScreenshots/orgadmin%20login.JPG)

### Add and View Driver

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/WebScreenshots/adddriverpage.JPG)

### Add and View Shuttle

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/WebScreenshots/addshuttle.JPG)

### Organization Admin Dashboard

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/WebScreenshots/dashboard.JPG)



# Mobile Application Screenshots

### Patron Sign up

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/Mobile-Screenshots/register.png)

### Patron Login

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/Mobile-Screenshots/login_customer.png)

### Book Ride Screen:

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/Mobile-Screenshots/book_ride.png)

### Select Source:

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/Mobile-Screenshots/customer_bookride1.png)

### Select Destination:

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/Mobile-Screenshots/customer_book_ride2.png)

### ETA:

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/Mobile-Screenshots/moving_car_1.png)

### Live ETA:

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/Mobile-Screenshots/moving_car2.png)

### Driver Login:

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/Mobile-Screenshots/login_driver.png)

### Driver Booking Alert:

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/Mobile-Screenshots/Notify_Driver.PNG)

### View Pickup Requests:

![](https://github.com/DharaniMuli/Hack-A-Roo-2019_VipraShuttle-Mobile/blob/master/Requirements/Mobile-Screenshots/driver_ride.png)




