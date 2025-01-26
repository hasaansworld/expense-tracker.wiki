# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

Through the **Group Expense Tracker API**, users can manage shared expenses and track group contributions to determine financial balances between members. Groups represent collections of expenses within the API structure that link expenses to particular activities, including trips or dinners and groups of people. Each expense entry contains details about the amount spent, participant information, and expense category. The system automatically calculates balances to reflect who owes or who must be paid.

As part of an extensive **financial collaboration platform**, this API foundation enables shared expense management capabilities. The group planning tool, operated by different software elements, utilizes this API to monitor expenses related to trips and events. Budget management applications can combine this API with other features to present all participant expenses through one unified display.

Through its **Group Expense Tracker API**, the system achieves both flexibility and modularity, enabling effortless integration between different ecosystem components. For example:
- The **user management service** provides authentication and profile management solutions, which support API access security.
- Through its **"settle-up" feature**, the API allows users to record payments for settling or clearing outstanding balances.
- The **reporting dashboard** can analyze API data to show group finance patterns as well as individual financial activities.

The API delivers shared expense features through its endpoints to handle user balance recording and management while enabling balance resolution among users, thus serving as an essential element for collaborative financial setups.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---


The expense tracker API has 3 primary concepts and then multiple related concepts. The first primary function is to create users. Users can then create groups. Each user can create multiple groups and each group has multiple users. Inside the groups, users can create expenses. Each expense is part of one group and involves multiple users. Expenses can be categorised into categories. Expense events like create, update and delete create notifications which are sent to all users involved in the expense. Each user also has balances that show how much they owe other users and how much they are owed (for example User X -15, User Y +20, User Z -4 would mean the user owes 15 to user X, 4 to user Z and is owed 20 by user Y). Inside each group users will have the option to "settle up" which would mean that they have paid their owed amount to another user and there balance with that user should be cleared to 0. The settle up command generates a special expense with a unique "expense_type".  Each group will also have the option to simplify debts which when turned on will simplify all balance calculations to determine the least amount of payments required to clear all balances (for example A owes B 10 and B owes C 10 would be simplified to A owes C 10). The main concepts and their relations are explained in the diagram below:

![Expense Tracker API concepts and their relations](https://github.com/user-attachments/assets/8ac450f7-047e-4de8-a9fe-2c2cbc59649b)

---


## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

There will be one client and one auxiliary service consuming this API

## Expense Manager Web Client
The web client will be the primary consumer of this API. It will have GUI to register and authenticate users, display their groups and group creation flow. It will have functions to add users to groups and add expenses inside the groups. It will display notifications regarding the expenses. User will be displayed a dashboard after logging in which will summarise their balances, expenses and spending statistics.

## Budgeting Android App
A budgeting android app will utilise the data of our expense tracker API to incorporate data into its overall functionality. The budgeting app will ask the user to "connect" to the API using either OAuth or API key. Once connected, it will auto fetch data from the API at regular intervals and implement budgeting related operations on the data to provide useful features to the user.

---


## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

To understand and compare the functionality of the **Group Expense Tracker API**, a similar API with related features was identified: the **Splitwise API**.

## **Splitwise API**

Users extensively employ the Splitwise API as their standard solution for tracking shared costs. The **Splitwise API** allows members to record their shared expenses and determine who owes how much to one another while automatically calculating balance distributions. The API includes functionalities that directly support the main features of the Group Expense Tracker API.

### **Functionality Provided**

#### **1. Expense Management**
- Users can submit expenses requiring details such as the expense amount, sharing group, and an expense description.
- Through corresponding endpoints, users can modify or eliminate expenses.

#### **2. Balance Calculation**
- The system performs automatic group expense analysis to determine which members owe money to others.
- The application provides a detailed breakdown of account balances for all members within each group.

#### **3. Group Management**
- Users can create and maintain groups to organize expenses for activities such as trips or events.
- Groups allow multiple users to manage individual transaction lists separately.

#### **4. Settle Debts**
- Users can track mutual payments with other participants to clear financial balances.

#### **5. Notifications**
- The API sends notifications to users for expense updates and reminders to settle their balances.

---

### **API Type**

The **Splitwise API** functions as a **CRUD REST API**. This classification is based on the following characteristics:
- It implements REST principles by providing endpoints for managing resources like expenses and groups with **create, read, update, and delete** capabilities.
- Users interact with resources using standard HTTP methods: `GET`, `POST`, `PUT`, and `DELETE`.
- The API lacks hypermedia-driven capabilities, as it does not include embedded navigation links for resource transitions.
- Resource-based CRUD operations define the API's core functionality, without any inclusion of RPC-style operations.

---

### **Example Client**

The Splitwise API powers the **Splitwise Mobile App**, which functions across iOS and Android platforms. The app leverages the API to:
- Allow users to input expenses in real-time as they occur.
- Present individual and group financial data through account statements.
- Enable users to settle debts via integrations with payment gateways like **PayPal** or **Venmo**.
- Notify users with reminders about outstanding balances.

---

### **Comparison and Justification**

The **Splitwise API** serves as the basis for the **Group Expense Tracker API**, offering comparable features such as expense tracking, balance assessment, and debt management. Analyzing the design of the Splitwise API helps in structuring robust endpoints and implementing functionalities essential for managing shared expenses in the Group Expense Tracker API.



---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Overview | Hassan Sultan | 20 minutes |
| Main Concepts | Hasaan Ahmed | 30 minutes |
| API uses | Aqib Ilyas | 10 minutes |
| Related Work | Hassan Abdullah | 20 minutes |