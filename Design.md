## <center> The Slot Booking Project </center>

### <center> Design Document </center>

Version | Date | Author(s) | Description
------- | ----- | ------------------------| ------------------- 
v1.0    | 09/11/20 | Zaidan Bhat (B18040) | Initial version
 | | | Aakash Maurya (B18042) | 
 | | | Chandan Prakash (B18050) | 
 | | | Kalyani Kumari (B18063) | 
 | | | Mohit Kumar (B18072) | 



#### Table of Contents
1. Introduction <br>
    1.1. Design Overview<br>
    1.2. Intended Audience	<br>
    1.3. References	<br>
2. Detailed Design	<br>
    2.1. Architecture	<br>
            <uL> 
                <li> Components </li>
                <li> Interfaces	</li>
            </ul>
    2.2. Algorithms and Data Structures	<br>
    2.3. External Data	<br>
            <uL>
                <li> Databases	</li>
                <li> Files	</li>
            </ul>
    2.4. Performance	<br>
    2.5. Test Scripts <br>

### Introduction
This project can be used to keep track of bookings done by customers and service providers. Service providers can use it as a tool to approve or reject bookings. Customers can easily send booking requests and can easily keep track of their previous bookings. The project also aims to ease the booking related transactions both for users and service providers. 

#### 1.1 Design Overview
The product is based on a GUI interface developed using LAMP. Users can log in and book lab equipment. The administration will then approve or schedule a booking. Anyone can use this tool to keep track of all previous booking and related payments.
This application has an access level. **Admin** and **User**. The admin has a super privilege to see all requests by users as the admin is responsible to accept a booking or not. Users can send a request to the admin to book equipment. User can see his/her previous bookings and details.   

#### 1.2 Intended Audience
This document is intended for software managers, coders, and testers.

#### 1.3 References

[1] Dr. Padmanabhan Rajan, The User Slot Booking Project, IIT Mandi, 09/11/2020. <br>
[2] What is LAMP?, https://techterms.com/definition/lamp <br>
[3] What is Xampp? https://www.how2shout.com/linux/how-to-install-xampp-on-ubuntu-20-04-lts/ <br>
[4] What is php? https://www.php.net/<br>
[5] How to run a project in Xampp? https://bitnami.com/stack/xampp<br>

### 2 Detailed Design
For rapid implementation and future expansion, the LAMP technology is used as the platform for Slot Booking Project (Ref. [2]).

#### 2.1 Architecture
The Slot Booking Project architecture (Fig. 1) conforms to the multi-tier, service-oriented architecture of LAMP. (Ref. [3]).

#### Entity - Relationship Diagram

![ER-diagram](https://user-images.githubusercontent.com/45814442/98572692-e92aa380-22db-11eb-9103-ec929c1206e5.png)



### Components
1. User
2. Admin 

### Interfaces

1. Customer Interface.
2. Admin Interface. 

#### 2.2 Algorithms and Data Structures
An array of objects is used to store equipment details. Lab Facilities are considered as one object. With every facility, it has its own cost that also varies on user to user depending on external to the inner user. 

#### 2.3 External Data

### Databases
Database c4dfed_facility_booking have following tables-
1. admin :- which stores the admin login details.
2. equipment :- stores the equipment details such as name, model, cost, usertype, ratetype etc.
3. record :- stores the booking record.
4. user :- stores the user details such as id, name, email, usertype, password etc.
5. login_details :- stores the user login details.
