### Revision History


Version | Date | Author(s) | Description
------- | ----- | ------------------------| ------------------- 
v1.0    | 09/11/20 | Zaidan Bhat (B18040) | Initial version
 | | | Aakash Maurya (B18042) | 
 | | | Chandan Prakash (B18050) | 
 | | | Kalyani Kumari (B18063) | 
 | | | Mohit Kumar (B18072) | 

 #### Table of Contents
1. Introduction <br>
    1.1. Need and Purpose <br>
    1.2. Intended Audience	<br>
    1.3. References	<br>
2. Description	<br>
    2.1. Features and Function	<br>
            <uL> 
                <li> Features </li>
                <li> Functionss	</li>
            </ul>
    2.2. Users <br>
    2.3. Operating Environment	<br>
            <uL>
                <li> Hardware </li>
                <li> Software </li>
                <li> External </li>
            </ul>
3. Specific Requirements <br>
    3.1. External Interfaces<br>
    3.2. Performance Requirements<br>
    3.3. Design Constraints <br>
    3.4. Additional Comments <br>
4. Appendix A 

## Introduction
This project aims to book slots to use equipments in Lab.

### 1.1. Need and Purpose
With the wide-spread availability of PCs, laptops and smartphones, lab equipments users can book thier slots online. When it comes to give an yearly report, the lab management finds it typical to retrieve all informations of lab equipment uses. Hence, there is a need for an inexpensive, easy-to-use slot booking tool. <br>

_SlotBooking tool_ fills this need.  It allows the lab management to have the availability of equipments instantly updated on its website.  Users and cocncerned faculties can see the availability and book equipments.  It is also integrated with a payment gateway which generates bills and also show previous uses (history).

### 1.2. Intended Audience
This document is intended for software managers and designers, and for sales and marketing people.  The managers of the labs may also read the document.

### 1.3. References
[1] Recommended Security Protocols for Online Banking Transactions, Recommendation R.73, Organisation for Secrecy in Securities, 2110.<br>
[2] Billing Interface for Class 3 Digital PABX, Standard G.893, Association of PABX Vendors, 1897.<br>
[3] “Capability Maturity Model”, Wikipedia, the free encyclopedia,l accessed on 25/10/2011, http://en.wikipedia.org/wiki/Capability_Maturity_Model<br>
[4] Pankaj Jalote, An Integrated Approach to Software Engineering, 3rd ed., Springer, 2005<br>

## Description

### 2.1. Features and Functions

#### Features
_SlotBooking_ can be used by several users at the same time.  Users access it via a browser.  It is intended for novice users and hence has extensive online help and validation of data.The Lab administration use it as a tool to maintain their register for equipment uses and accpet/reject a booking by users.

#### Features
The front-desk module handles<br>
    1. front-desk reservations<br>
    2. front-desk checkin and checkout<br>
    3. search for reservations, guests, etc<br>

The guest module handes<br>
    1. room availability<br>
    2. reservation request with offline payment<br>
    3. online reservation with online payment<br>
    4. online cancellation and offline cancellation request<br>

### 2.2. Users
1. Managers
2. Equipment users

### 2.3. Operating Environment

#### 2.3.1. Hardware
_SlotBooking_ requires an entry-level PC for labs with up to 100 equipmemts.  Users can use any thing which support browsing.

#### 2.3.2. Software
The _SlotBooking_ server can run on any recent version of Linux, such as Ubuntu, Debian, Fedora Core, Redhat Enterprise, etc.  It requires:
    1. Apache 4.5 or later
    2. Tomcat 5.6 or later
    3. PHP 5.6
The _SlotBooking_ user-interface works with any of the following graphical browsers on any hardware and OS:
    1. Firefox 5.0
    2. Internet Explorer 7.2
    3. Chrome 2.0
    4. Safari 3.6
    5. Opera 2.3
Higher versions of these browsers are likely to work but cannot be guaranteed.

#### 2.3.3. External
This product is useful only in a capitalist, democratic society.

### Specific Requirements

### Administrator - 
1. Can log in and see pending requests of users.
2. For every equipment, he/she can approve or reject a request<br>
  2.1. If approved for the preferred slot, booking status = OK. <br>
  2.2. If rejected for the preferred slot, a message with the next available time has to be sent to that user by the admin (manual kind of   thing).<br>

3. Admin needs a yearly report in which it is shown usage of equipment is shown, the name of users, revenue generated, etc are shown. This yearly report will be manually made but the admin should have the option to mail all the users that please provide us your achievements (publications) that you acquired working with the equipment.
4. Admin wants the utility to see bookings details on a yearly basis or monthly basis.
5. Admin can see the usage of a particular user.
6. Admin can see the usage of particular equipment.
7. Admin can generate a billing invoice for a user purchase.
8. Admin can generate revenue of equipment for a particular period of time.
9. (Optional) Admin and user can chat in remarks 
10. (Optional) Asks for publication details i.e. if they achieved something significant by the time they are returning their item or any time later, they can add it with the details of the equipment issue.


### User (Customer) - 
1. Can book equipment for a period of time.
2. users can log in to his account.
3. Users can make an account. Info about him - Name, Institute, Supervisor or Faculty, Company/ Incharge, Master Student, Funding source, etc.
4. Users can see their previous bookings.
5. Users can book equipment, telling its usage, time period, etc.
6. Users can see the costs of every equipment.
7. Users can book multiple types of equipment at a time.
8. User is usually a Master student, working under a faculty. Frequently uses the equipment.
9. Users can see the amount (order statistics) for the usage of equipment.
10. Users can ask for bill invoices.
11. Users do experiments and sometimes (their experiments are published). They can share publication details with the admin.
12. No need to share the results of every experiment.


#### 3.1. External Interfaces

#### 3.2. Performance Requirements
On an entry-level PC acting as server, with 100 equipments, the maximum response time for any online request must be less than 2 secs.

#### 3.3. Design Constraints
<ul>
<li>Every equipment has some usage cost.</li>
<li>Cost is mentioned in the website.</li>
<li>Charges depend on time of use.</li>
</ul>
### Booking 
booking _id, user_id, equi_id, date of the booking, time starts, time end, cost, rate, amount, 

#### 3.4. Additional Comments
This document describes a software product purely for project submissions.  It is only related to our project.

## 4. Appendix A






