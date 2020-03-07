## Participants
  * [x] Kayacan Vesek
  * [x] Emre Hoşer
  * [x] M. Zeynep Çayırçimen
  * [x] Volkan Bulca
  * [x] Mısra Yavuz
  * [x] Sertay Akpınar
  * [x] Yaşar Selçuk Çalışkan
  * [x] Muhammed Halas
  * [ ] İsmet Sarı 

## Questions & Answers

* **Q1:** What is the estimated daily usage of the app per user?<br/>
**A1:** There is no related constraint about this. Any reasonable value is okay.

* **Q2:** How many users do you except to sign in?<br/>
**A2:** There is also no related constraint about this.

* **Q3.1:** How many admins do you want to exist?<br/>
**A3.1:** Not predetermined.
  * **Q3.2:** Can an admin be a customer/seller?<br/>
  **A3.2:** Yes.
  * **Q3.3:** How can a user be an admin?<br/>
  **A3.3:** This shouldn't be an option reachable to every user on the platform. Administration decides who will be an admin.
  * **Q3.4:** What are the responsibilities of an admin?<br/>
  **A3.4:** Removing faulty products, removing offensive comments, any control related issues.<br/>

* **Q4:** Should there be any speaking searching mechanism?<br/>
**A4:** Optional.

* **Q5:** Should there be a device recognition system so that when logged in from an unknown device, an email should be sent to inform the customer and offer to change their password?<br/>
**A5:** Optional. Nice to have. Also pay attention to KVKK. Ask for permissions on sign up, on taking credit card informations and etc.

* **Q6:** How often should the application remind to change the password?  <br/>
**A6:** There is no need for a constraint/reminder like this. But there can be some constraints about passwords like it should contain an uppercase letter, some amount of numbers and so. When the user first determines his/her password, there can be a indication of how secure his/her password is.

* **Q7:** Should there be some payment methods other than credit/debit card (pay cell etc. from GSM operators)?<br/>
**A7:** Optional.

* **Q8:** How many credit cards can be saved for a single customer?<br/>
**A8:** No constraints. Also, saving credit card information should also be optional.

* **Q9.1:** Should vendors mention about the stock of their products? <br/>
**A9.1:** Vendors must inform the platform about their stocks. Informing customers is a design choice. You can give information to customer like how many items are left in stock. 
  * **Team:** There can be notifications about the products the customer wants to be informed like "let me know when stock is updated" or "let me know when there is a discount on this". These notifications can be sent about the products on the customer's lists. For other products, it can be optional to receive.
  * **Q9.2:** Does a product becomes reserved when it's added to cart? When should the stock be decreased?<br/>
  **A9.2:** Most reasonable way is to not decrease the stock when it's added to cart. When the customer is done browsing and wants to check out, then the product is reserved for him/her for 10-15 minutes. When the time is up, if the customer is not finished with the order, stock is increased again. 
  * **Q9.3:** Can a product remain in customers' lists when it's out of stock?<br/>
  **A9.3:** Yes.

* **Q10.1:** Is a user be able to be both a vendor and a customer?<br/>
**A10.1:** No. If a customer wants to be a vendor, he/she should open another account.
  * **Q10.2:** How to deal with e-mail duplications in that case?<br/>
  **A10.2:** You can keep e-mail informations on different sections for customers/vendors. When checking if the e-mail is used on sign up before, you can check if that e-mail is used as a customer sign up before and so, rather than checking all e-mails.

* **Q11:** What is the necessary information for the users' types in the registering process?<br/>
**A11:** The ones stated on the report are enough. No need for additional information. 

* **Q12:** Is the location information are necessary for a vendor that does not have any store(only online seller)?<br/>
**A12:** Yes, the vendor must have at least 1 legal address. We don't accept vendors from home, sending second-hand products. Our vendors should have some depot, and they should pay their taxes. Also, a vendor can have multiple addresses. 

* **Q13:** In which stage of ordering should the payment is done?<br/>
**A13:** There can be a 3-day period for the customer to confirm that the order has arrived, and after customer confirms, the payment can be transferred to the vendor. The customer must be able to extend the period if the order has not arrived. Also, customer can be notified when there is 1 day left for its confirmation. If the customer does not take any action within the period, the order can be confirmed.

* **Q14:** Which side will cover the shipping costs for shopping vendor or customers?<br/>
**A14:** Shipping costs are covered by the vendor no matter what. The vendor can add the cost of shipping to price of the order, or don't. 

* **Q15.1:** After which stage, orders cannot be canceled? <br/>
**A15.1:** Before vendor ships the products, order can be cancelled. After vendor ships and shares the tracking number information on the platform, customer should not be able to cancel the order. This can also motivate vendors to speed up their shipping processes. 
  * **Q15.2:** Do we need to check if the tracking no. is valid? <br/>
  **A15.2:** You don't need to. If any vendor tries to abuse this, admins can take care of it.

* **Q16:** What is the expected maximum number of users to be served at the same time? <br/>
**A16:** No constraints on this. 

* **Q17:** What is the desirable response time? <br/>
**A17:** It should be around 10 ms for most of the time. It should not exceed 1s.

* **Q18:** Can the user make comments or ratings without buying the product? <br/>
**A18:** It's better not to allow this. Vendors can make biased comments on their products and also on others' products. Also, comments may have character limits. 

* **Q19:** Should user comments be published instantly or be moderated? <br/>
**A19:** You can add moderation to the process later if you encounter some problems. Yet, adding it later can be hard to implement. It's up to your choice.

* **Q20:** Is there a limit on how many lists can a customer have? <br/>
**A20:** There is no limitation on the number of lists that a customer can have but it would be nice if there is an option for adding whole list to the cart.

* **Q21:** What are the conditions for customers to return a product(Time, usage, etc.)? <br/>
**A21:** Customers should directly communicate with the vendors if they want to return a product. Platform shouldn't be involved the return process. If customer and vendor cannot come to an agreement, they should be able to open a dispute. Messages between customers and vendors should be recorded in case of a dispute.
