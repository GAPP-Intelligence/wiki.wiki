## 1.	Introduction

### 1.1.	Purpose
This document is meant to delineate the features of GAPP Rider app, to serve as a guide to the developers on one hand and a software validation document for the prospective client on the other. It specializes in and provides delivery services across different cities in Pakistan with over * riders. Users can order from food app from any locations in the selected cities.
With advancement of Technology, life of a person has becoming quite busy. Now he doesn’t have the time to wait at restaurant to buy food. GAPP Rider provides a quick delivery service to its users at nominal charges with various options like pick up locations etc. Who would like to go to the crowded restaurant? GAPP Rider app is the best options for today’s busy lifestyle.
### 1.2.	Scope
Scope contains to the GAPP rider application’s features for making it live.  It focuses on the company, the stakeholders, and applications, which allow for online orders and delivery.
### 1.3.	Functionality
This section contains the requirements for the GAPP rider application. These requirements are organized by the features. Features are then refined into use case diagrams to capture the functional requirements of the system. All these functional requirements can be traced using tractability matrix. 





## 2.	Overall description 
The graphical user interface designed for GAPP Rider application consists of following pages: <br/>
                **User Interface Description** <br/>
![GAPP Rider Components](https://www.figma.com/file/a0tfjEmxbXAV4f3zojI2An/Documentation?node-id=26%3A2)
* Login Page
* Home 
* Earning page
* Menu page

The GAPP rider app has three basic modules, the riders, the communication link, and the central server. The database where to store information on in the rides and the orders are stored in system. The main user of GAPP rider app is the rider. He shall use the features like orders, earning.  

### 2.1.	 Rider

The rider shall be able to be in different states, these states are: <br/> 
**Offline** - the rider is logged out <br/> 
**Available**- the rider is logged in and available for new customers. <br/> 
**Waiting for customer** - the driver is logged in, has got an order, and is currently waiting for the customer’s response. <br/> 
**delivering an order**- the rider is logged in and is currently delivering an order to a destination. <br/> 
**Soon available** - the driver is logged in and will be available in a certain amount of time.

**Use case:** <br/>
![Rider Use Case](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=0%3A1)

1. If a rider is not logged in to the system, the operations are limited to login.
1. The log in shall be confirmed by contact number and password.
1. A rider can only log in if he is in the state offline.
1. The system shall notify the rider whether a log in was successfully done or not.
1. When a rider is logging in, information about the position shall be sent to the GAPP admin panel 
1. When a rider has logged in, the rider shall be in state available.
1. A rider shall be able to log out only if the rider already is logged in and is in state available.
1. The log out shall be confirmed by contact number and password.

1. The system shall notify the rider whether a log out was successfully done or not.
1. When the rider logged in arrival time, the time and zone shall be sent to the system.
1. When a rider switches states, the central shall be informed of it.
1. When a rider switches to the state soon available, the system shall estimate how long it will take for the rider to become available.
1. When rider take the order from restaurant, the status shall be in the state delivering an order.
1. When the rider is idle the state shall be in the state available.


### 2.2.	Orders

The most important feature of GAPP rider app is orders. User can pick order, deliver order, and update order’s status. </br>

1. The rider shall be able to receive new orders from restaurants and deliver to the system.
1. If there is not an available rider for the order, the order shall be waited with different pick-up time.
1. The system shall notify the driver if an order from the driver was successfully sent to the system or not.
1. It shall only be possible to receive orders in the state available.
1. It shall be possible to deliver orders in all states, except offline.
1. When a rider receives an order, the order can either be accepted or cancelled.
1. If an order is not accepted nor denied within a time-out limit, the order shall be automatically assigned to another rider.

### 2.3.	Positioning System
The positioning system is a part of the GAPP Rider app’s components. 

There are two modes for the positioning system: <br/> 
**Normal mode** - The rider has no order in the bucket. The positioning system sends information to the central about the positioning. <br/> 
**Meter mode** - When the meter is running, i.e., there is an order, the positioning system sends exact coordinate to the app administrator and customer every 30 seconds. This to be able to record the path a ride takes. This information is used in case of complaints.

The positioning information from a ride is stored in the central for all rides. The zone information that is sent in normal mode should not be stored.

To be able to fulfil the requirements in normal mode, a zone concept must be present in the positioning system. It should be possible to update the zones via the ordinary communication link.

**Requirements:**

1. The positioning system should deliver a zone indicating the position of a rider when the rider is in the state Available.

1. The positioning information of a rider in the state Available is only sent when there is an update. That is, when the information in the central is no longer accurate.

1. The positioning system should be able to send the exact positioning when the rider is delivering an order.
1. When the meter is running the position is sent every 30 seconds to the central.
1. The central system should send updates on the traffic overview as soon there is a change in a zone, either on available riders or on available orders.

### 2.4.	Communication Link
The requirements for the communication are made up by mostly non-functional requirements. The communication is primitive in the sense of context awareness but handles issues like guaranteed delivery and fault recovery. The communication has two main components: The transmission and the communication server. The server is responsible for sending the information to the correct receiver. The media used depends on receiver and current conditions regarding the receiver. The basic function of the communication is to transmit digitally coded information.

**Requirements:**

1. The communication interface shall accept text messages to send to rider or customer.
1. All coding of the messages shall be handled by the GAPP Rider app system and central system.
1. The communication link shall be able to guarantee delivery and be able to recover from failures.
1. The communication between the rider and the communication link shall be using private system belonging to the GAPP Rider and company.
1. The communication between the central and the communication link shall be done through a permanent network connection.
1. The system shall be scalable but must initially handle *riders. 
1. It shall be possible to send messages from the communication link to groups of riders or single rider.
1. The communication link shall support both rider information and delivery information.

### 2.5.	Central/GAPP admin panel
The central component GAPP admin panel has two main functions:
* Serving as the interface for the administrator.
* Storing information about available rider. Typically, the order information is stored here.

For the former, feature style notation is used to define the requirements. The latter is dealt with in the requirements for the order, as the function spans all the components.

### 2.6.	Administrator

The administrator shall be able to be in different states, these states are: <br/> 
**Offline** - the administrator is logged out <br/> 
**Online** - the administrator is logged in

1. If an administrator is not logged in to the system, the operations are limited to just login.
1. The log in shall be confirmed by user identification and password.
1. The system shall notify the administrator if a log in was successfully done or not.
1. An administrator shall be able to log out only if the administrator already is logged in.
1. The system shall notify the administrator if a log out was successfully done or not.






## 3.	Other requirements:

### 3.1.	Non-Functional Requirements
### 3.1.1.	Reliability
The system provides storage of all databases on redundant computers with automatic switch over.
The reliability of the overall program depends on the reliability of the separate components.
The main pillar of reliability of the system is the backup of the database which is continuously maintained and updated to reflect the most recent changes.
Thus, the overall stability of the system depends on the stability of container and its underlying operating system.

### 3.1.2.	Availability
The system should be always available, meaning the user can access it, only restricted by the down time of the server on which the system runs. In case of a of a hardware failure or database corruption, a replacement page will be shown. Also, in case of a hardware failure or database corruption, backups of the database should be retrieved from the server and saved by the administrator. Then the service will be restarted. It means 24 X 7 availability.

### 3.1.3.	Security
The system uses * in all transactions that include any confidential customer information.
The system must automatically log out all customers after a period of inactivity. Sensitive data will be encrypted before being sent over insecure connections like the internet.

### 3.1.4.	Maintainability
A central database is used for maintaining the database and the application server takes care of the site. In case of a failure, a re- initialization of the program will be done. Also, the software design is being done with modularity in mind so that maintainability can be done efficiently.
3.1.5.	Portability
The end- user part is fully portable, and any android system should be able to use the features of the system, including any hardware platform that is available or will be available in the future. 

### 3.2.	Technical requirements 
This system will work on client-server architecture. It will require an internet server, and which will be able to run application. The system should support some commonly used browser such as Internet Explorer etc.
