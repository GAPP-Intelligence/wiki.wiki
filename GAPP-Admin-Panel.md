## 1. Introduction

### 1.1.  Purpose 
 The purpose of the Software Requirement Specification (SRS) is to present a detailed description of the GAPP admin panel. It explains the purpose and features of the system, the interfaces of the system, what the system does, the constraints under which it must operates and how the system will react to external stimuli. This document establishes best practices through application business requirements, business processes, functional and data requirements. The outcome is the creation of a useful and actionable dashboard, simplifying complex business requirements to provide users with a glance awareness of current performance. This document is intended for both the stakeholders and the developers of the system.
### 1.2. Scope of Project:
This system is designed to maximize the businesses productivity by providing tools to assist in automating the business activities and process, which would otherwise have to be performed manually. By maximizing the system administrator’s work efficiency and production the system meets the user’s needs while remaining easy to understand and use.
More specifically, this system is designed to allow a system administrator to manage the users of his website/app and assign them their roles according to queries received.  The software facilitates the administrator with orders and menu handling. The system also contains a relational database containing a list of users, drivers, riders, and menus.

## 2. overall Description

### 2.1 GAPP Admin Panel Core Components
![Admin Panel components](https://www.figma.com/file/a0tfjEmxbXAV4f3zojI2An/Untitled?node-id=22%3A2)
### 2.2 Product functions:
1. The system provides the system administrator/user with the ability to manage users. This includes functionality to add, view, edit, and delete users from the system. In addition, the system provides the system administrator with the ability to manage users’ roles (add, view, edit, and delete).
1. Once the user roles have been defined, the system administrator becomes able to assign users to a selected role(s).
1. The user roles are defined by permissions and will dictate what level of website/application the user will view and/or perform tasks on.
1. The system provides menu listing management capability.
1. System provides the app integration Configuration. This also includes any of app or website environments.
1. The system provides users with the ability to check the total number of orders in a Dashboard.
1. The system provides the system administrator/user with the ability to manage the level of website/App visibility for each user (Rider/Driver, System Admin, Public). The App/website view for each user will be determined by which role each user is assigned.
1. The system allows the administrator to handle the menu categories.
1. system administrator can check the status of the orders.
1. The system is designed to be relevant for the audience to which it’s intended. Its content will be scalable for future expansion and growth.
1. The system is designed with the intention of remaining functional 100% of the time except for scheduled maintenance.
### 2.3 System Environment
The GAPP admin panel System has two active actors and one cooperating system. The system administrator can access the system panel through the web. The administrator accesses the entire system directly.

### 2.4 Functional Requirements Specification
This section outlines the use cases for user. The system administrator is main actor in this system.

**2.4.1 Administrator Use Case**

**Use case:** **Handle users** <br/>  **Diagram**: <br/> 

**Brief Description** <br/> The Reader accesses the GAPP admin panel, select manage users or manage drivers. <br/>  **Initial Step-By-Step Description** <br/>  Before this use case can be initiated, the GAPP admin panel administrator has already accessed the panel.

1. The administrator chooses users.
1. The system displays the choices to the administrator .
1. The Reader selects the “manage users”.
1. The system presents the users panel to the administrator .
1. The Reader chooses to add, search, edit, deactivate, or reset the users.
1. The system provides the requested results.
1. The Reader can also selects the “manage driver”.
1. The system presents the users panel to the administrator .
1. The Reader chooses to add, search, edit, deactivate, or reset the drivers. <br/> 
1. The system provides the requested results. <br/> 

**2.4.2 Use case: Update slider** <br/> 
**Diagram:** <br/> 

**Brief Description** <br/>  The administrator adds/updates a new slider image.

**Initial Step-By-Step Description** <br/>  Before this use case can be initiated, the Administrator has already accessed the admin panel of the GAPP.

1. The Editor selects slider.
1. The system presents a choice of adding or updating.
1. The Editor chooses to add, search or to update.
1. The system links to the App or website .
1. If the administrator is adding an image, the system asks to upload files in image format.
1. The administrator can edit or delete slider image. <br/> 

**2.4.3 Use case: order** <br/> 

**Diagram:** <br/> 

**Brief Description** <br/>  The administrator manages orders.

**Initial Step-By-Step Description** <br/> Before this use case can be initiated, the Editor has already accessed the article using the Update use case.

1. The administrator selects to order.
1. The system presents a list of order activities with their status.
1. The order activities options are placed, delivered, ongoing and cancel .
1. The administrator can view the order number, shop number, order status, username, assigned to and date.
1. The administrator can add, delete, search, or reset action.
1. The system verifies that the order is still an active entity and will proceed to delivery.
1. If the order is cancelled, the system will remove it from the active order list.

**2.4.4 Use case:  Menu category** <br/>
![Menu Catagory](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=11%3A67)
 

 

**Brief Description** 

The administrator manages menu category. 

 

**Initial Step-By-Step Description** 

 

1. The administrator selects “menu category”.  

1. The system presents a list of menu category with their status. 

1. The order status options are active and deactivate. 

1. The administrator can view the order number, shop number, order status, username, assigned to and date. 

1. The administrator can add, delete, search, or reset action. 

1. If the category is deleted, the system will remove it from the menu order list.  

**2.4.5 Use case:  manage listing** <br/>
![Manage Listing](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=11%3A86)

 

 

**Brief Description** 

The administrator manages listing. 

 

**Initial Step-By-Step Description** 

 

1. The administrator selects “manage listing”.  

1. The system presents a list of menu category with their status. 

1. The order status options are active and deactivate. 

1. The administrator can add, edit, deactivate, delete, search, or reset action. 

1. If the menu item is deleted, the system will remove it from the menu order list.  

 

**2.4.6 Use case:  Android setting** <br/>
![Android Setting](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=11%3A105)

 

 

**Brief Description** 

The administrator manages android setting.. 

 

**Initial Step-By-Step Description** 

1. The administrator selects “android”.  

1. The administrator can select the image for the application icon. 

1. The administrator can select the image for the splash screen. 

**2.4.7 Use case:  Website** <br/>
![Website Setting](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=11%3A124)

 

 

**Brief Description** 

The administrator manages website setting.. 

 

**Initial Step-By-Step Description** 

 

1. The administrator selects “website”.  

1. The administrator can select the action for website title. 

1. The administrator can select the action for website description. 

1. The administrator can select the action for website URL. 

### 2.5 Non-Functional Requirements 

The non-functional requirements are going to include a couple categories that we use to benchmark the project. There is the measurement of time taken to process the pages, reliability of our application to store data and retrieve data, recoverability of the applications state in case of failure, and integrity of information provided by the GAPP admin panel. 

**Time taken**

The time taken to serve pages is how the software will deliver results to users. This includes having low delays during heavy traffic on the GAPP panel, as well as retrieving data efficiently during high demand. 

**Reliability**

Reliability is measured by whether the web application can be accessed to write or read. Reliability will make sure the data that is saved is valid, and test cases can be made to check data validity. 

**Recoverability** 

Recoverability is the ability to return to a functioning state if something were to go wrong. This is achieved by creating backups regularly. 

**Integrity**  

The integrity of the information provided by GAPP application should be enforced by following strict guidelines. Any information that doesn’t follow the guidelines will be rejected by the web application. 

 

**Security** 

*  GAPP admin panel uses Active Directory for member/ administrator authentication to Intranet 

*  GAPP admin panel uses system-based security roles for authorization to system modules and core components 

*  Application shall be configured with a Secure protocol  

* Modules published to external users are integrated and made available through public-facing App or website Internet website without password requirements. 

The server on which the GAPP admin panel resides have its own security to prevent unauthorized write/delete access. There is no restriction on read access. The use of email by a system administrator or user is on the client systems and thus is external to the system. The PC on which the GAPP admin panel resides have its own security. Only the administrator has physical access to the system and the program on it. There is no special protection built into this system other than to provide the administrator with manage access to the GAPP Admin panel to manage his business.  

· The specific hardware configurations for webserver, database server and GAPP operator desktops is determined in collaboration with IT Staff to follow applicable GAPP admin panel Standards. 

**System Specifications:** <br/>

**Production environment**
  *Application** - Server – Windows 10  
*Database**** - Server – SQL Server  

**Testing environment**

**Application** - Server - Windows 10  

**Database** - Server – SQL Server  

**Security Model Windows web security model** 

The specific hardware configurations for webserver, database server and GAPP operator desktops is determined in collaboration with IT Staff to follow applicable GAPP admin panel Standards. 

## 3. Specific Requirements

### 3.1 System Interfaces:
Describe the dependency and relationship requirements of the system to other enterprise/external systems. Include any interface to a future system or one under development. For clarity, a graphical representation of the interfaces should be used when appropriate. The system has the capability to interface with the data sources. The system has the capability to interface with the other systems in future versions of the GAPP admin panel.

### 3.2 Hardware Details:
GAPP admin panel is currently working on IT Infrastructure including servers, network, and power. It is our assumption that these infrastructure enhancements will be sufficient to support the GAPP admin panel system.
If any infrastructure deficiencies are identified during the updating process of the developed GAPP admin panel solution, the project manager will be notified proactively. Hardware specifications are refined as the application development process progresses and additional information becomes available.
### 3.3 Environments:
Production environment:
Test environment:
Development environment:
The specific hardware configurations for webserver, database server and GAPP operator desktops is determined in collaboration with IT Staff to follow applicable GAPP admin panel Standards.
### 3.4 Software Planned System Specifications:
**Production environment** <br/>
**Application** - Server – Windows 10 <br/>
**Database** - Server – SQL Server <br/>
**Testing environment** <br/>
Application - Server - Windows 10 <br/>
Database - Server – SQL Server
**System development platform:**
Security Model Windows web security model
### 3.5 Policy and Regulation Requirements
Specify relevant applicable laws, regulations, policies, and standards that affect the operation and performance of the system, as well as any relevant external regulatory requirements, or constraints imposed by normal business practices. 3.5.1 Policy Requirements

All end users of the system other than Public and developing team comply with all applicable security requirements and policies prior to being granted access to the GAPP Admin panel
### 3.6. Regulation Requirements
1. • Applicable requirements are identified by development team prior to development Section

### 3.7 Security Requirements
GAPP admin panel uses Active Directory for member/ administrator authentication to Intranet
GAPP admin panel uses system-based security roles for authorization to system modules and core components
Application shall be configured with a Secure protocol
Modules published to external users are integrated and made available through public-facing App or website Internet website without password requirements. The server on which the GAPP admin panel resides have its own security to prevent unauthorized write/delete access. There is no restriction on read access. The use of email by a system administrator or user is on the client systems and thus is external to the system. The PC on which the GAPP admin panel resides have its own security. Only the administrator has physical access to the system and the program on it. There is no special protection built into this system other than to provide the administrator with manage access to the GAPP Admin panel to manage his business.
### 3.8 Training Requirements
Documentation would be provided
### 3.9 Initial Capacity Requirements
Specify the initial capacity requirements for the system. An initial estimation can be established using current data amounts, planned number of users, and estimated number of activities. Identifies the highest and lowest estimated number of actions and processing expected usage (including any seasonal peaks) for capacity planning for storage and memory requirements for the application or project

Identify any specialized hardware requirements that must be purchased or upgraded prior to development, or in support of the implementation, of the application or project. Identify any specialized software requirements that must be purchased or upgraded prior to development, or in support of the implementation, of the application or project.
### 3.10 System Acceptance Criteria
Specify the general system acceptance criteria specified and agreed upon by the developer team and key stakeholders that is used to accept the product. For example:

updated system must successfully interface with existing applications for transferring of applicable data.
Data storage capacity must be designed to accommodate data.
Test Cases and User acceptance testing is defined
Successful initial data migration and setup


