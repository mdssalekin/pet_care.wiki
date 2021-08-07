# Software Requirements Specification <br/> for <br/> Pet Care



**Prepared by**<br/>
Md. Shirajus Salekin - 142 0990 043<br/><br/><br/>



**North South University**<br/>
**Software Engineering (CSE - 327)**<br/>
**14 July 2020**




# Revision History

|Revision  |Date         |Author(s)              |Description   |
|----------|-------------|-----------------------|--------------|
|1.0       |14.07.2020   |Md. Shirajus Salekin   |              |
|2.0       |01.08.2020   |Md. Shirajus Salekin   |              |

# Chapter 1
## Introduction
We fall in love with the innocence of things. In the modern world, Pet is one of the things which we love more than many complex minded people to get mental satisfaction which brings peace in mind. A pet is like a another member of a family. They live around us. They need proper take care as human do. But problem occur on taking care when we need to travel where pets are much more difficult. For this hassle, many pet lovers avoid taking responsibility of pets. Focusing on the taking care issue, this application has come up with a solution by bringing pet lovers on a floor.

### 1.1 Purpose
All most every pet lover faces problems when they will have to travel. In this problem, a friend may help by keep the pet which is a rare case. Pet need foster home in which they will get good environment with proper take care until their owner come. A virtual foster home will help by connecting pet lovers in a platform. Individual will find someone who is renting space where a pet can be kept with proper take care. 

### 1.2 Intended Audience
* Developers
* Project Testers
* Marketing Department

### 1.3 Intended Use
* **Developers:** <br/>
Developers can use this SRS to easily understand what’s the project about, which part they should focus more, which part to improve, find if there is any scope to add new features or function for any upgrade.

* **Project Testers:** <br/>
Testers can use this SRS to test the software as per requirements. This will make the testing more organized as from SRS testers can easily get the idea where to look and what error or bug they should be looking for.

* **Marketing Department:** <br/>
Marketing department can use this SRS to get an idea about what they are going to promote and what
are the features of this project and how this features will help the clients or users.

### 1.4 Product Scope
Basically this web based application is for Pet lover's or people who have pet in their home. This is a completely new application that we will built from scratch which will contain some features and will ease up the sufferings that Pet lover faces to take care their pet when they are far from home for days.<br/>

Benefits of this web application:
1. User can get foster home information for their pet.
2. User can earn by renting their allocated space for pet.
3. User can user can get pet food.
4. User can adopt pet.

Objective of our web application is to:
1. create a floor for pet lovers.
2. earn from space what is allocated for owners existing pet. 

Goals:
1. Our goal is to ensure that, every pet should get proper take care if their is abroad.
2. We are providing online service so that user can look up foster home for pet.
3. User can order food by pet category.
4. User can earn extra money.

### 1.5 Risk Definition
1. Conversations may disrupt due to unstable internet connection.
2. Too many server request is not controllable for the server.
3. Too much user at a same time can cause server traffic.


# Chapter 2
## Overall Description
We are going to build a web based application that will provide very useful online platform to the users who are pet owners or lovers. It will be a common platform for service takers (pet owner, pet lovers) and service provider (pet owners who have enough space to keep another pet). This is completely a new product and we are going to built it from scratch.

### 2.1 User Classes and Characteristics
This web based application helps pet owners. Those who want foster home for their pet can take proper guidelines from this application. This application is user friendly so anyone can use this application for their emergency situation.
* user can be pet owner.
* user can be pet lover.
* user can be pet food seller.
* user can be veterinarian.

### 2.2 User Needs
Pet owner will be using this application for their emergency situation. If they need online consultancy with doctor, emergency foster home, emergency pet food. They will find this services from using this software. If pet owners need emergency doctor or expert to treat their pet, expert will go home and treat their pets. On the other hand, veterinarian, experts and pet food dealer will be able to communicate with the users using this application.

### 2.3 Operating Environment
Operating environment for "Pet Care" is as listed below:
* Operating system: Any kind of OS which supports browsing, android and ios.
* Database: MySQL.
* Platform: JAVA, React.js Framework.

### 2.4 Constraints
* We have to develop the application in Java language.
* The developed system must work in the client’s operating environment, which is Windows.
* We have to finish the project within 2 months.

### 2.5 Assumptions
* Users can read and write English.
* Users have devices that support internet service.
* Users have internet connection.
* Users need GPS enabled device for better look up.
* Users are familiar with web browsing and can interact with website


# Chapter 3
## Requirements

### 3.1 Functional Requirements
1. **As a user** <br/>
**I want to** book a foster home for my pet<br/>
**so that,** when i am abroad or in tour, i will not have concern for my pet until i return.
#### Confirmation
* User will have to put his/her name, age, NID number/Passport number/Birth Certificate number, contact number, email id and house address to register.
* User will have to verify face identification by opening selfie camera.
* User must have a personal mobile banking account(Bkash, Nagad or Rocket).
* User will have to look up for a foster home.
* If the foster home have standard for my pet, user will be able to intersect with the foster home owner.
* If the user do not find any foster home, they will get a foster home by emergency contact.
2.  **As a user** <br/>
**I want to** earn by the app <br/>
**so that,** i can have some extra money along with my daily activities. 
#### Confirmation
* User will have to put his/her name, age, NID number/Passport number/Birth Certificate number, contact number, email id and house address to register.
* User will have to verify face identification by opening selfie camera.
* User will have to add photos of his/her home where foster pet will be kept.
* User will have to add about his/her pet maintaining experience and their types.
* User must have a personal mobile banking account(Bkash, Nagad or Rocket).
* If the above process goes perfectly, user will be verified.
3. **As a user** <br/>
**I want to** sell pet food on the app <br/>
**so that,** I can earn money.
#### Confirmation
* User will have to put his/her name, age, NID number/Passport number/Birth Certificate number, contact number, email id and house address to register.
* User will have to verify face identification by opening selfie camera.
* User will have to add photos of food as an item along with proper description and price.
* User must have a personal mobile banking account(Bkash, Nagad or Rocket).

### 3.2 Non Functional Requirements
**Performance Requirements:** <br/>
* The system must not accumulate high numbers of users without any fault.
* Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.

**Security Requirements:**
* System will use secure database.
* System will also have secure transaction gateway.

**Error Handling:**
* OS must handle expected or non-expected errors in ways that prevent loss in information and long down time period.

**Safety Requirements:**
* System use must not cause any harm to human users.


# Appendix A
## Glossary
**SRS:** A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction. <br/>

**NID:** The National Identity Card (NID) is a compulsory identity document issued to every Bangladeshi citizen upon turning 18 years of age. The NID is a government issued photo ID just like the Bangladeshi Driver’s licence, which is also a bio-metric, microchip embedded, smart identity card. The NID is required by Bangladeshi citizens for multiple essential public services, such as obtaining utility connections, as well as private services, such as opening bank accounts, in Bangladesh.







