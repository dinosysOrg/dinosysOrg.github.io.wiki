# What is project breakdown?
Project Breakdown is the document in which define three major aspects of every project:
- Time
- Cost
- Scope

Based on business initial requirements, PM/BA need to analyze and come up with the list of functionalities for the solution, estimate them and plan the timeline.

In Dinovative, this is the document PM/BA need to prepare for client's project lead.
# Project Breakdown Process
## Define High Level User Flow
PM/BA analyze all documents from business to answer these questions:
- What does this solution build? (Mobile App, Web, Web App, etc.)
- What is the value of this solution? And why does business need this solution?
- Who will use this platform?
- How do they use this platform?

After answered all these questions, PM/BA need to draw the High Level User Flow, which indicates the basic operational flow of the platform (what they can do, what the platform does)

Tool: https://www.draw.io/

Sample High Level User Flow: https://www.draw.io/#G1XugPsZ1EPQO_H9Bx3mKVzD6qlAeBjCnk

![](https://2.pik.vn/201877046978-ee39-4523-b0a3-853b425ed615.png)

## Define High Level System Module
Based on the High Level User Flow, PM/BA need to breakdown the platform into module level
Each platform should have:
- Backend module
- Frontend module (could be Web + App if they share the same module)
- Extra system integration (if have)

![](https://2.pik.vn/201863eec765-c155-4d75-b9f0-44e719f32606.png)

![](https://2.pik.vn/201847232ed5-a428-4fe6-9d4d-a66ff72c21b7.png)

## Define Task Breakdown
From the System Module, each module will be broken into user stories.
Each user story should be a standalone feature but still contribute to the purpose of the system module

Breakdown Template: https://docs.google.com/spreadsheets/d/1pteaBZuqigKtymkOXk3gID1OkVJ7TWUUBTLFL-4BmTw/edit#gid=1788596169

### Divine breakdown into smaller platforms
* The spreadsheet should be divided into multiple platform based on users:
* Common groups of user:

|User|Platform|Notes|
|:----------|:-------------|:------|
|System Admin (sysadmin)|Admin Portal|The main administration of the BE|
|Supplier|Supplier Portal|This can be the same with Admin Portal but with limited access on module view|
|Customer Support|Customer Support Portal|This can be the same with Admin Portal but with limited access on module view|
|Mobile User|Frontend|User who will use the platform on mobile devices|
|Web User|Frontend|User who will use the platform on frontend webs|

Depending on the security requirement, Admin Portal can be used for most groups of user, with each group has a limited access based on role and authorization.

In case these Portals need to be deployed on different servers then there will be extra tasks on API connections between them
### Breakdown by each module
* For each module, PM/BA should breakdown both Front-end and Backend at the same time
* What is the purpose of the module, how do both FE and BE fulfill the purpose?
* Generally, to develop any module, developers will have to: design data model, admin view to control the information in the model (unless they want to query and insert directly in DB), get/collect data from/to customer's view, handle data logic, return the result
* How to incorporate these into the breakdown?

| Platform   |      User Story      |  Purpose |
|:----------|:-------------|:------|
|Backend|As a sysadmin, I can view the list of customer request|Design the data model, admin view of the data model|
|Backend|As a sysadmin, I can view/create/edit customer request detail|Create/Edit form to insert into data model, usually serve as the screen after admin clicks on data table entry|
|Frontend| As a user, I can view the list of my customer request| Customer's view of current user's request|
|Frontend| As a user, I can view my customer request detail| Additional customer's view of request, in case the list doesn't contain all information|
|Backend| Prepare API to GET request (optional)|BE to create API to send request details to FE|
|Frontend| Integrate GET request API (optional)|FE to integrate with the above API from BE|
|Frontend|As a user, I can submit a new request|Customer's view to create and fill in form and submit button|
|Backend|Prepare API to POST request (optional)| BE to create API for FE to call to insert into data model|
|Frontend|Integrate with POST request API (optional)| FE to integrate with the above API from BE|
|Backend|As a sysadmin, I can approve/reject a customer request| Logic to deal with the request|
|Frontend|As a user, I can receive notification upon my customer request has been approved/rejected|Customer will be notified when there is a change in their request|

### System Integration
* In case the platform need to integrate with external system then it should be reflected in the breakdown as well
* Usually, it's BE job to collect information from FE, integrate with API from external system to handle logic and return results to FE
* For payment gateway, sometimes it's FE job to redirect to the gateway web view to input additional information (HSBC, 123Pay, etc.) then make the transaction, collect transactionID and send to BE for data storage
## Common Breakdown
### Backend Administration
**Administration - User Management**

Administration Account

| Module   |      Sub-module      |  User Story | Detail |
|:----------|:-------------:|:------|:------|
| Administration |User Management| As a sysadmin, I can login/logout to the admin portal| Login screen + admin authentication|
|||As an sysadmin, I can view the list of all managing accounts in the Admin Portal|These are administrating accounts that control the the Admin Portal/Backend|
|||As a sysadmin, I can View/Create/Edit an administrating account detail| Detail screen of administrating accounts, same with create/edit form|
|||As a sysadmin, I can deactivate/reactivate an administrating account| Admin can deactivate another admin account, in case the administrator left the company|
|||As a sysadmin, I can assign/remove role from administrating account| Admin can select the role for another admin account, to set permission for admin account|


**Administration - Role Management**

These are roles, which define the permission for each administration account

| Module   |      Sub-module      |  User Story | Detail |
|:----------|:-------------:|:------|:------|
| Administration |Role Management| As a sysadmin, I can view the list of roles in the system| Table view of current existing roles|
|||As a sysadmin, I can View/Create/Edit a role detail| Detail screen of role, same with create/edit form, and permission|
|||As a sysadmin, I can deactivate/reactivate a role| Admin can deactivate or reactivate an existing role, to disable it|
|||As a sysadmin, I can set permission for role| Controller permission view to indicate which functionalities the role is allowed to use (optional as small systems usually don't need) |

**Administration - Authorization Engine**

These are technical tasks to implement the role permission

| Module   |      Sub-module      |  User Story | Detail |
|:----------|:-------------:|:------|:------|
| Administration |Authorization| Build the permission controller list| List out all permission from controller|
|||Logic to handle permission| Setup logic |

**Administration - Notification (for mobile application)**

These are application push notifications

| Module   |      Sub-module      |  User Story | Detail |
|:----------|:-------------:|:------|:------|
| Administration |Notification| Prepare Firebase to push notification| We're using Firebase service to push notification to mobile application|
|||As a sysadmin, I can view the list of notification message| List of push notifications |
|||As a sysadmin, I can view/create/edit a notification message detail| Detail view to create/edit/view a notification message|
|||As a sysadmin, I can push notification message to all users/a single user| Mass push/Single push notification|

**Administration - Audit Log**

These are audit log which track all information changes in Admin Portal

| Module   |      Sub-module      |  User Story | Detail |
|:----------|:-------------:|:------|:------|
| Administration |Audit Log| As a sysadmin, I can view audit log| Table view of all information changes including: Old Info, New Info, Changed by, Changed time|
||| Audit Log Engine | Engine to record all information changes |

### Profile Management
The common breakdown for customers to register for accounts and platform login

**Backend - Profile Management**

| Module   |      Sub-module      |  User Story | Detail |
|:----------|:-------------:|:------|:------|
| Profile Management |Profile Management| As a sysadmin, I can view the list of customer profiles | Table view of all existing customers|
||| As a sysadmin, I can view/edit customer profile detail | Detail view of customer profiles, usually including: first name, last name, phone number, email, home address, etc. |

**Backend - Transaction History**

| Module   |      Sub-module      |  User Story | Detail |
|:----------|:-------------:|:------|:------|
| Profile Management |Transaction History| As a sysadmin, I can view the list of transactions for each profile account | Table view of all transaction|
||| As a sysadmin, I can view transaction detail | Detail view of transaction, usually including: order number, purchased date, shipping address, billing address, etc. |

**Frontend - Profile Registration**

| Module   |      Sub-module      |  User Story | Detail |
|:----------|:-------------:|:------|:------|
| Profile Management |Profile Registration|As a unregistered customer, I can register for an account| Register to create an account|
||| As a registered customer, I can signin to my account  | Sign In view |
||| As a registered customer, I can request to reset my password| Reset password flow|
||| As a registered customer, I can signout of my account| Signout logic|

**Frontend - Profile Detail**

| Module   |      Sub-module      |  User Story | Detail |
|:----------|:-------------:|:------|:------|
| Profile Management |Profile Detail|As a signed in customer, I can view/edit my profile detail|Detail view + edit all profile information|
||| As a signed in customer, I can edit my password|Change password flow|

**Frontend - Notification View**

| Module   |      Sub-module      |  User Story | Detail |
|:----------|:-------------:|:------|:------|
| Profile Management |Notification View|As a signed in customer, I can view my push notification list|List of push notification|

**Frontend - Transaction History View**

| Module   |      Sub-module      |  User Story | Detail |
|:----------|:-------------:|:------|:------|
| Profile Management |Transaction History View|As a signed in customer, I can view the list of my transactions |Transaction List view|
||| As a signed in customer, I can view my transaction detail| Detail view of a transaction|