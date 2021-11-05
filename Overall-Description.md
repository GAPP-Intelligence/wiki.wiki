## 2.1 GAPP Admin Panel Core Components




























## 2.2 Product functions:	

2.2.1: The system provides the system administrator/user with the ability to manage users. This includes functionality to add, view, edit, and delete users from the system. In addition, the system provides the system administrator with the ability to manage users’ roles (add, view, edit, and delete). 
2.2.2: Once the user roles have been defined, the system administrator becomes able to assign users to a selected role(s). 
2.2.3: The user roles are defined by permissions and will dictate what level of website/application the user will view and/or perform tasks on.
2.2.4: The system provides menu listing management capability.
 2.2.5: System provides the app integration Configuration. This also includes any of app or website environments.
2.2.6: The system provides users with the ability to check the total number of orders in a Dashboard.
 2.2.7: The system provides the system administrator/user with the ability to manage the level of website/App visibility for each user (Rider/Driver, System Admin, Public). The App/website view for each user will be determined by which role each user is assigned.
2.2.8: The system allows the administrator to handle the menu categories.
2.2.9:  system administrator can check the status of the orders.
 2.2.10: The system is designed to be relevant for the audience to which it’s intended. Its content will be scalable for future expansion and growth.
2.2.11: The system is designed with the intention of remaining functional 100% of the time except for scheduled maintenance.



## 2.3	System Environment
         The GAPP admin panel System has two active actors and one cooperating system. The system administrator can access the system panel through the web. The administrator accesses the entire system directly. 
2.4	Functional Requirements Specification
	This section outlines the use cases for user. The system administrator is main actor in this system.
2.4.1	Administrator Use Case

Use case:  Handle users
Diagram:


Brief Description
The Reader accesses the GAPP admin panel, select manage users or manage drivers.
Initial Step-By-Step Description
Before this use case can be initiated, the GAPP admin panel administrator has already accessed the panel.

1.	The administrator chooses users.
2.	The system displays the choices to the administrator .
3.	The Reader selects the “manage users”.
4.	The system presents the users panel to the administrator .
5.	The Reader chooses to add, search, edit, deactivate, or reset the users.
6.	The system provides the requested results.
7.	The Reader can also selects the “manage driver”.
8.	The system presents the users panel to the administrator .
9.	The Reader chooses to add, search, edit, deactivate, or reset the drivers.
10.	The system provides the requested results.





2.4.2 Use case:  Update slider
Diagram:

Brief Description
The administrator adds/updates a new slider image.

Initial Step-By-Step Description
Before this use case can be initiated, the Administrator has already accessed the admin panel of the GAPP.

1.	The Editor selects slider.
2.	The system presents a choice of adding or updating. 
3.	The Editor chooses to add, search or to update.
4.	The system links to the App or website .
5.	 If the administrator is adding an image, the system asks to upload files in image format.
6.	The administrator can edit or delete slider image.



2.4.3 Use case:  order
Diagram:






Brief Description
The administrator manages orders.

Initial Step-By-Step Description
Before this use case can be initiated, the Editor has already accessed the article using the Update Article use case.

1.	The administrator  selects to order. 
2.	The system presents a list of order activities  with their status.
3.	The order activities options are placed, delivered, ongoing and cancel .
4.	The administrator can view the order number, shop number, order status, username, assigned to and date.
5.	The administrator can add, delete, search, or reset action.
6.	The system verifies that the order is still an active entity and will proceed to delivery.
7.	If the order is cancelled, the system will remove it from the active order list. 









