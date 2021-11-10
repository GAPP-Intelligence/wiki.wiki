## 1.	Introduction

The introduction of the Software Requirements Specification (SRS) provides an overview of the entire consumer website SRS with purpose, scope, definitions, and overview of the SRS. The aim of this document is to gather and analyze and give an in-depth insight of the complete consumer website by defining the problem statement in detail. Nevertheless, it also concentrates on the capabilities required by stakeholders and their needs while defining high-level product features. The detailed requirements of the consumer website are provided in this document.

### 1.1.	Purpose
The purpose of the document is to collect and analyze all assorted ideas that have come up to define the system, its requirements with respect to consumers. Also, it predicts and sort out how we hope this product will be used to gain a better understanding of the project, outline concepts that may be developed later, and document ideas that are being considered, but may be discarded as the product develops.

This document is meant to delineate the features of consumer website, to serve as a guide to the developers on one hand and a software validation document for the prospective client on the other. The Online Shopping System (OSS)for grocery and pharmacy shop application is intended to provide complete solutions for administrator as well as customers through a single get way using the internet. It will enable administrator to setup online shop, customer to browse through the shop and purchase them online without having to visit the shop physically. The administration module will enable a system administrator to approve and reject requests for new products and items and maintain various lists of shop category.
In short, the purpose of this SRS document is to provide a detailed overview of our software product, its parameters, and goals. This document describes the project's target audience and its user interface, hardware, and software requirements. It defines how our client, team and audience see the product and its functionality.

### 1.2.	Scope
Primarily, the scope pertains to the E-Store product features for making consumer website project live.  It focuses on the company, the stakeholders, and applications, which allow for online sales, distribution, and marketing of products.
### 1.3.	Functionality
This subsection contains the requirements for the consumer website. These requirements are organized by the features. Features are then refined into use case diagrams and to sequence diagram to best capture the functional requirements of the system. All these functional requirements can be traced using tractability matrix. 

### 1.3.1.	Sell Configured to Ordered Products.

* The system displays all the products that can be purchase.
* The system allows user to select the product.
* The system displays all the available components of the product to purchase.
* The system enables user to add one or more component to the cart.
* The system notifies the user about any conflict in the current configuration.
* The system allows user to update the shopping to resolve conflict in the current scenario.
* The system allows user to confirm the completion of shopping

### 1.3.2.	Provide comprehensive product details.
* The system displays detailed information of the selected products.
* The system provides browsing options to see product details.

### 3.1.3	Detailed product Categorizations

* The system displays detailed product categorization to the user.

### 1.3.3.	Provide Search facility.

* The system enable user to enter the search text on the screen.

* The system enable user to select multiple options on the screen to search.

* The system displays all the matching products based on the search

* The system displays only * matching results on the current screen.

* The system enable user to navigate between the search results.

* The system notifies the user when no matching product is found on the search.


### 1.3.4.	Maintain customer profile.

* The system allow user to create profile and set his credential.

* The system authenticates user credentials to view the profile.

* The system allow user to update the profile information.

### 1.3.5.	Provide personalized profile
* The system displays both the active and completed order history in the customer profile.

* The system allow user to select the order from the order history.

* The system displays the detailed information about the selected order.

* The system displays the most frequently searched items by the user in the profile.

* The system allow user to register for surveys in the profile
### 1.3.6.	Contact confirmation.

* The system maintains customer contact information as a required part of customer profile.

* The system sends an order confirmation to the user

### 1.3.7.	Detailed invoice for customer.

* The system displays detailed invoice for current order once it is confirmed.

### 1.3.8.	Provide shopping cart facility.
* The system provides shopping cart during online purchase.
* The system allow user to add/remove products in the shopping cart.
### 1.3.9.	Allow multiple payment methods.
* The system displays available payment methods for payment.

* The system allow user to select the payment method for order.


### 1.3.10.	Allow online change or cancellation of order.

* The system displays the orders that are eligible to change.

* The system allow user to select the order to be changed.

* The system allow user to cancel the order

* The system allow user to change shipping, payment method.

* The system notifies the user about any changes made to the order.

### 1.3.11.	Allow Online Product reviews and ratings

* The system displays the reviews and ratings of each product when it is selected.

* The system enables the user to enter their reviews and ratings.








## 2.	Overall Description
### 	
### 2.1.	Product perspective
The product is a web-based system that allows the customer to shop virtually using the Internet and allow customers to buy the items of their desire from the store. It is aimed towards the vendors who want to reach out to the maximum cross-section of customer and common people who can be potential customer. It is user-friendly, ‘quick to learn’ and reliable application for the above purpose.
### 2.2.	Product functions
It consists of two modules: <br/>
**Customer module Administrator module**
* A customer should have a user account for carrying out transactions.
* Administrator provides the customer with an account following proper registration procedures to prevent malpractices in the transactions.
* Any visitor is allowed to browse through the product list, their prices.

**Account Management (AM):** AM allows users to create, edit, and view accounts information. It also allows the user to log-in/out of the system. <br/>
**Search Engine (SE):** SE is the tool that assists the user in finding a specific item in the database. It can receive search criteria, find search criteria, and return the results of the search. <br/>
**Product Management (PM)**: PM allows administrator to manage the product line shown on
the web site. <br/> **Shopping Cart (SC):** SC is temporary storage for customers shopping on the web. Items from the inventory can be reserved in a virtual cart until the customer decides to purchase. <br/>
**Purchasing and Payment (PP)**: PP is used to approve and transfer payment from buyers
when purchasing items in the cart.

### 2.3.	Characteristics 
There are following types of users in consumer website Online Shopping System.

**Administrators:** The administrators have complete control over all the activities that can be performed. <br/>
* They verify the user after he/she registers.
* They must provide rules for the transactions.
* They must maintain the website and update the same making necessary changes at times.
* They must take care of the security issues involved in the transactions.
* They must inform the users about their transaction status and keep them updated about the progress through emails.
* Any failures in the system must be detected and repaired.

**Customers:** They are the registered members of the online store website. They can view the list of products and purchase items.


### 2.4.	Constraints 
* The main constraint here would be the checking the genuineness of the buyer, which is not always possible. There can be security risks involved.
* Real-life credit card validation and Banking system is not implemented.
	
### 2.5.	Assumptions and dependencies

* Administrator is created in the system already.

















## 3.	Specific requirements

### 3.1.	External interface requirements
### 3.1.1.	User interfaces
The user interface is web-based, allowing users to remotely access the system via several browsers. Users will be able to use the software through applications such as Microsoft Internet Explorer, Mozilla. Each part of the user interface intends to be as user friendly as possible. The fonts and buttons used are intended to be very fast and easy to load on web pages. The pages will be kept light in space so that it won’t take a long time for the page to load. The starting page will be a home page regarding the store and several buttons with the specific category of the products sold. The customer will be given an option to search a product or a category through the search option provided on the website. In adding product to his/her cart, the customer will only have to add the desired product to be purchased and drop it to the cart. While in removing the product, he/she will select the item in the cart and specify quantity of items to be removed and clicks the button ‘Remove Item’. There will be buttons added for the managing of accounts of the customer and the administrator.

### 3.1.2.	Hardware interfaces
Since the application must run over the internet, all the hardware shall require connecting internet will be hardware interface for the system.

### 3.1.3.	Software interfaces
During consumer website development, we must design dynamic website interfaces, create website functions and a database system, edit photos and pictures, so it has a set of software requirements.

### 3.2.	Functional requirements

### 3.2.1.	Use case 1	
**Customer**

**Use Case:** Register account <br/>
**Diagram:** <br/>
![Register Account](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=4%3A2)




**Description:** Register a new customer account with the system. <br/> **Steps:**
1.Customer first clicks on the button or link to initiate registration process.
1.System prompts the customer to fill out his/her first name, last name, shipping address, contact number and their password.
1.Customer enters fields.
1.System validates the customer's information.
1.System creates a new account for the Customer.
1.System displays an account home page to Customer.

**Use Case:** Log-in account <br/>
**Diagram:**  <br/>
![Login ](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=4%3A3)

**Description:** Login to a customer account with the system. <br/> **Steps:**
1. Customer clicks on the button or link to initiate the login process.
1. System prompts the customer for his/her contact number and password.
1. System verifies the information.
1. System displays account home page to the Customer.

**Use Case:** Log-out account <br/>
**Diagram:** <br/>
![Logout](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=4%3A4)



**Description:** Logout the customer account on the system. <br/> **Steps:**
1. Customer clicks the button or link to initiate logout process.
1. System displays the home page.

**Use Case:** Manage account <br/>
**Diagram:** <br/>
![Manage Account](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=4%3A5)



**Description:** Edit the customer account details. <br/> **Steps:**
1. Customer clicks the button or link to initiate the process to edit the account.
1. System displays the account home page to the Customer.
1. Customer clicks the button or link to edit the account details.
1. System verifies the changes.
1. System stores new account information

**Use Case:** Search Product <br/>
**Diagram:** <br/>
![Search Product](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=6%3A60)


**Description: **Customer searches the desired product. <br/> **Steps:**
1. Customer enters a category or name of the product in the search engine.
1. System searches the matching product.
1. System displays the results.

**Use Case:** Add item to cart <br/>
**Diagram:** <br/>
![Add item in cart](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=6%3A61)



**Description:** Customer adds item(s) in the cart. <br/> **Steps:**

1. Customer specifies the quantity of item(s) to be ordered.
1. System checks the availability of the product.
1. Customers add the desired item and drops it to the cart.
1. System adds the item(s) to the cart.
1. Customer confirms the items in the cart.
1. Customer returns to product listings.


**Use Case:** Remove item from cart <br/>
**Diagram:** </br>
![Remove Item](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=6%3A62)


**Description:** Customer removes item(s) in the cart <br/> **Steps:**
1. Customer selects the item in the cart and clicks the button to initiate the deletion of item(s).
1. System prompts the customer to specify quantity of items to remove from cart.
1. Customer confirms the number of items to remove.
1. System removes the item(s) from the cart.

**Use Case:** Confirm order <br/>
**Diagram:** <br/>
![Confirm Order](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=6%3A63)





**Description:** Customer places and confirms an order. <br/> **Steps:**

1. Customer clicks the button or link to initiate the confirmation process.
1. System calculates order of items in the shopping cart.
1. System presents the customer with the account details.
1. Customer confirms account details.
1. Customer confirms order.
1. System stores order confirmation and order details.
1. System sends email confirmation to the Customer.

**Administrator**

**Use Case:** Log-in account <br/>
**Diagram:** <br/>
![Log in](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=4%3A3)


**Description:** Login to an Administrator account with the system. <br/> **Steps:**

1. Administrator clicks button or link to initiate login process.
1. System prompts the Administrator for contact number and password.
1. System verifies information.
1. System displays account home page to Administrator.

**Use Case:** Logout account <br/>
**Diagram:** <br/>
![Log out](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=4%3A4)



**Description**: Logout the Administrator account on the system. <br/> **Steps:**
1. Administrator clicks button or link to initiate logout process.
1. System displays home page

**Use Case:** Add product <br/>
**Diagram:** <br/>
![Add item](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=6%3A61)


**Description:** Add product to the system. <br/>
1. Administrator clicks the button or link to initiate Add Product process.
1. System prompts the Administrator to fill out product name, product id, product description, product price, upload a product image, number of items in inventory, and availability of product.
1. System validates the new product information.
1. System creates a new product page for the new product.
1. System displays the newly created product page.

**Use Case:** Delete product <br/>
**Diagram:** <br/>
![Delete product](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=6%3A64)



**Description:** Remove product to the system. <br/> **Steps:**
1. Administrator clicks the button or link to initiate Remove Product process.
1. System prompts the Administrator to select a product by searching or viewing a list of products.
1. System validates the product information.
1. System removes the product page and product information from the system.
1. System displays the newly created product page.

**Use Case:** Update product <br/>
**Diagram:** <br/>
![Update Product](https://www.figma.com/file/V90yuumter8AMWkugEXyjj/welcome?node-id=6%3A65)


**Description:** Update Product attributes within the system. <br/> **Steps:**
1. Administrator clicks the button or link to initiate Update Product Attributes process.
1. System prompts the Administrator to select a product by searching or viewing a list of products.
1. System displays all the product attributes and allows Administrator to update the product name, product id, product description, product price, update the product image, product availability, and/or the number of items in the inventory.
1. System validates the product information.
1. System updates the product page and product information within the system.
1. System displays the newly updated product page.


### 3.3.	Performance requirements

Maximum possible quick response to the orders is required, also should provide fast updating of records. The changes if any made should be reflected automatically in the next screens.
### 3.4.	Design constraints
The design constraints are that the browser at each place may not follow similar screen resolutions, browsers etc. This can lead to the website not having the impact it is planned to have.
### 3.5.	Software system attributes
The necessary qualities of software products are

### 3.5.1	Security:
The application is password protected and any updating of new product entries and order processing is done by only administrators. System will use secured database. Normal users can just read information, but they cannot edit or modify anything except their persona! and some other information. System users have different types of users and every user as access constraints.

### 3.5.2	Maintainability:
The application is to be designed so that it is easily maintained. Also, it should allow incorporating new requirements in any module of system.

### 3.5.3	Reliability:
 System should be able to handle around thousand users at the same time.


### 3.5.4	Portability

The application will be easily portable on any system.
