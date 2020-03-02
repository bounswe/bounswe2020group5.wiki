## Glossary
*  **Amazon-EC2:** by allowing users to rent virtual computers on which to run their own computer applications.
*  **Admin User:** A person who is responsible for system sustainability and management in general
*  **Guest User:** A person who does not have an account and have restricted access to the application
*  **Search:** A tool to help the users find the relevant contents for given input words in the application
*  **Server:** something that shares data or resources among multiple clients or performing computation for a client
*  **Sign In:** Entering to the application by providing correct email and password
*  **Sign Up:** Creating an account to be a member of application
*  **User:** A person that interacts with the application
*  **Docker:** It is a tool designed to make it easier to create, deploy, and run applications by using containers.

## 1. Functional Requirements

<ul>

<details>
<summary> <strong>1.1 User Requirements</strong> </summary>

<details>
<summary> <strong>1.1.1 User Basics </strong> </summary>

* **1.1.1.1 Sign Up**
  * **1.1.1.1.1.** Guests shall be able to sign up as a customer by providing their name, surname, e-mail address, location and choosing a password and a user name. Location information shall be given using Google Maps.
  * **1.1.1.1.2.** Guests shall be able to sign up with their Google or Facebook account.
  * **1.1.1.1.3.** If the guests wants to sign up as vendor, they shall provide their phone number, tax identification number, commercial registry number, reference code(optional), type of the product to sell and IBAN of their bank account. 
  * **1.1.1.1.4.** Vendors shall also provide their profile links at other e-commerce platforms or their own website links. (speeds up your application evaluation process, optional)

* **1.1.1.2. Sign In**
  * **1.1.1.2.1.** Users shall be able to sign in with their e-mail or user name and password.
  * **1.1.1.2.2.** There shall be a "forgotten password" button in case the user forgets the password.
  * **1.1.1.2.3.** Users shall be able to sign in with their Google account or Facebook account.

* **1.1.1.3. Profile**
  * **1.1.1.3.1.** Each user shall have a profile page.
  * **1.1.1.3.2.** Users shall be able to set their profile to be public or private.
  * **1.1.1.3.3.** Public profiles shall be visible to all users and guests.
  * **1.1.1.3.4.** If a user profile is private, then the profile shall only be visible to its followers.
  * **1.1.1.3.5.** Vendor's profile shall contains seller rating, type of products they sell, products' prices and contact info.
  * **1.1.1.3.6.** Customer's profile shall contains previous orders, assessments about the sellers and products, address and user info, discount coupons and saved credit cards.
  
* **1.1.1.3. User Types**
  * **1.1.1.3.1.** Guest: A user who is using the platform but has not signed up yet.
  * **1.1.1.3.2.** Customer: A user who is able to use all the functionality of the system other than selling products.
  * **1.1.1.3.3.** Vendor: A user who is able to sell products on the platform, in addition to the features that customers have.
  * **1.1.1.3.4.** Admin: An administrative user who is able to ban users and manage the whole system processes.

</details>
<br>

<details>
<summary> <strong>1.1.2. User Interactions</strong> </summary>

* **1.1.2.1. Rating The Product**
  * **1.1.2.1.1.** Users should be able to rate the products.

* **1.1.2.2. Commenting on Products**
  * **1.1.2.2.1.** Users should be able to comment on the products.

* **1.1.2.3. Search**
  * **1.1.2.3.1.** Users should be able to search for products and vendors. See 1.5 for more info.

* **1.1.2.4. Communication**
  * **1.1.2.4.1.** Users should be able to communicate with vendors through direct messaging.

* **1.1.2.5. Carts**
  * **1.1.2.5.1.** Users should be able to add products to their cart.
  * **1.1.2.5.2.** Users should be able to remove products from their cart.

* **1.1.2.6. Lists**
  * **1.1.2.6.1.** Customers should be able to create private lists.
  * **1.1.2.6.2.** Customers should be able to add products to their lists.
  * **1.1.2.6.3.** Customers should be able to delete products from their lists.
  * **1.1.2.6.4.** Customers should be able to delete their lists.

* **1.1.2.7. Orders**
  * **1.1.2.7.1.** Customers should be able to make and cancel orders and follow their orders. See 1.3 and 1.4 for more info.
  



</details>
<br>

<details>
<summary> <strong>1.1.3. Vendor Specific Interactions </strong> </summary>

* **1.1.3.1. Adding New Product**
  * **1.1.3.1.1.** Vendors shall be able to add a new product to the platform with the necessary information of products(price, condition, category, etc.)
  * **1.1.3.1.2.** Vendors shall be able to sell as many products as they want.
  * **1.1.3.1.3.** Vendors shall be able to mention about the stock of a product.

* **1.1.3.2. Communication**
  * **1.1.3.2.1.** Vendors shall be able to communicate with admins about orders.
  * **1.1.3.2.2.** Vendors shall be able to communicate with customers that text themselves through direct message.

* **1.1.3.3. Product Sold by Different Vendors**
  * **1.1.3.2.1.** Vendors shall be able to sell the same product with another vendors.

* **1.1.3.4. Orders**
  * **1.1.3.3.1.** Vendors shall be able to follow all processes about their ordered products as the customers.
  * **1.1.3.3.2.** Vendors shall be able to cancel an order during the order processing stage.

* **1.1.3.5. Recommendation System**
  * **1.1.3.5.1.** Customers shall be able to be recommended based on their interactions on the platform.




</details>

<br>

<details>
<summary> <strong>1.1.4. Customers Specific Interactions </strong> </summary>

* **1.1.4.1. Customers' Lists**
  * **1.1.4.1.1.** Customers shall be able to create their own lists and carts.
  * **1.1.4.1.2.** Customers shall be able to add as many products as they want to their baskets.

* **1.1.4.2. Communication**
  * **1.1.4.2.1.** Customers shall be able to communicate with vendors through direct messaging.

* **1.1.4.3. Orders**
  * **1.1.4.3.1.** Customers shall be able to follow their orders via the orders page.
  * **1.1.4.3.2.** Customers shall be able to see their active and delivered orders with sufficient information about the orders.
  * **1.1.4.3.3.** Customers shall be able to cancel their active orders.
  * **1.1.4.3.4.** Customers shall be able to return their delivered orders.

* **1.1.4.4. Notifications**
  * **1.1.4.4.1.** Customers shall be able to be notified about changes in products that are in their lists or favorites.
  * **1.1.4.4.2.** Customers shall be able to set alarm for a certain price and choose to be notified if the price of product goes below the chosen price.

* **1.1.4.4. Recommendation System**
  * **1.1.4.4.1.** Customers shall be able to be recommended based on their interactions on the platform.
 

</details>


<br>

<details>
<summary> <strong>1.1.5. Searching/Listing </strong> </summary>

* **1.1.5.1. Search Bar**
  * **1.1.5.1.1.** Users should be able to search for both product pages and vendor profiles using the search bar. Search results should also include semantic results, similar vendors and similar products.

* **1.1.5.2. Filter**
  * **1.1.5.2.1.** Users should be able to filter products based on brand, vendor, price range, rating, and discount rate.

* **1.1.5.3. Sorting**
  * **1.1.5.3.1.** Users should be able to sort products based on bestsellers, newest arrivals, price, number of customer reviews, rating, and number of comments.


</details>
<br>

</details>
<br>



<details>
<summary> <strong>1.2 System Requirements </strong> </summary>

<ul>
<details>
<summary> <strong>1.2.1 Security </strong> </summary>

* **1.2.1.1. Sign Up**
  * **1.2.1.1.1.** Every customer should receive an account verification email.
  * **1.2.1.1.2.** Passwords should be at least 8 characters which must include at least one uppercase, one lowercase character and a number
  * **1.2.1.1.3.** For safety, customers should enter their password twice while signing up.

* **1.2.1.2. Sign In**
  * **1.2.1.2.1.** Customers can only enter wrong password 3 consecutive times. After that, the account must get blocked and an email is sent for giving information about the trial.
  * **1.2.1.2.2.** Customers must be reminded to change their passwords regularly.

* **1.2.1.3. Payment**
  * **1.2.1.3.1.** For the payment, all credit card information must be given, including proper card number with 16 characters, expiration date and CVV (3 character security code).

* **1.2.1.4. Privacy**
  * **1.2.1.4.1.** The rules for GDPR and KVKK must be followed to protect the private information of customers
</details>
<br>


<details>
<summary> <strong>1.2.2. Performance </strong> </summary>

* **1.2.2.1** The system should be able to respond to requests in at most 5 seconds. 
* **1.2.2.2** The system should be able to serve 500 users at the same time. 
* **1.2.2.3** The system should cache frequently accessed contents to deliver faster and reduce response time. 


</details>
<br>

<details>
<summary> <strong>1.2.3. Deployment </strong> </summary>


* **1.2.3.1. Deployment on a Server**
  * **1.2.3.1.1.** The system shall be deployed on Amazon EC2 server 
* **1.2.3.2. Docker**
  * **1.2.3.2.1.** The system shall has docker technology to ease the development and deployment processes.



</details>

<br>
<details>
<summary> <strong>1.2.4. Availability </strong> </summary>


* **1.2.4.1 Web Access**
  * **1.2.4.1.1** Chrome browser that supports all versions since 2011.
  * **1.2.4.1.2** Firefox browser that supports latest version.
  * **1.2.4.1.3** Safari browser that supports all versions since 2014.
  * **1.2.4.1.4** Opera browser that supports all versions since 2016.

* **1.2.4.2. Mobile Access**
  * **1.2.4.2.1** The system shall be compatible with Android 5.1 or higher version.

</details>
<br>
<details>
<summary> <strong>1.2.5. Accessibility </strong> </summary>


* **1.2.5.1** The system must maintain itself every Monday between 3.00 am and 3.05 am regularly.
* **1.2.5.2** Every user shall receive an alert message 1 hour before the maintenance of the system stars.  

</details>

<br>

</details>

<br>
</ul>



## 2. Non-Functional Requirements

<ul>
<details>
<summary> <strong>2.1. Protocol</strong> </summary>

* **2.1.1.** The system should meet the standards written in the W3C protocol published by Web Annotation Working Group.

* **2.1.2.** In order to increase the functionality of the system, it should also follow the W3C Activity Streams protocol.



</details>
<br>


<details>
<summary> <strong>2.2. Ethical Issues </strong> </summary>

* **2.2.1.** When users sign up they should accept Privacy Policy.
* **2.2.2.** When users sign up they should accept Terms of Use.
* **2.2.3.** User data should be processed according to the rules specified by GDPR and KVKK.


</details>
<br>


## 2. Non-Functional Requirements

<ul>
<details>
<summary> <strong>2.1. Protocol</strong> </summary>

* **2.1.1.** The system should meet the standards written in the W3C protocol published by Web Annotation Working Group.

* **2.1.2.** In order to increase the functionality of the system, it should also follow the W3C Activity Streams protocol.



</details>
<br>


<details>
<summary> <strong>2.2. Ethical Issues </strong> </summary>

* **2.2.1.** When users sign up they should accept Privacy Policy.
* **2.2.2.** When users sign up they should accept Terms of Use.
* **2.2.3.** User data should be processed according to the rules specified by GDPR and KVKK.


</details>

<br>

<details>
<summary> <strong>1.2.3. Deployment </strong> </summary>


* **1.2.3.1. Deployment on a Server**
  * **1.2.3.1.1.** The system shall be deployed on Amazon EC2 server 
* **1.2.3.2. Docker**
  * **1.2.3.2.1.** The system shall has docker technology to ease the development and deployment processes.



</details>

<br>
<details>
<summary> <strong>1.2.4. Availability </strong> </summary>


* **1.2.4.1 Web Access**
  * **1.2.4.1.1** Chrome browser that supports all versions since 2011.
  * **1.2.4.1.2** Firefox browser that supports latest version.
  * **1.2.4.1.3** Safari browser that supports all versions since 2014.
  * **1.2.4.1.4** Opera browser that supports all versions since 2016.

* **1.2.4.2. Mobile Access**
  * **1.2.4.2.1** The system shall be compatible with Android 5.1 or higher version.

</details>
<br>


<details>
<summary> <strong>1.2.5. Accessibility </strong> </summary>


* **1.2.5.1** The system must maintain itself every Monday between 3.00 am and 3.05 am regularly.
* **1.2.5.2** Every user shall receive an alert message 1 hour before the maintenance of the system stars.  

</details>

<br>

</details>


<br>


</ul>

