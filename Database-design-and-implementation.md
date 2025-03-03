# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---
## Expense Tracker API - Database Overview

The **Expense Tracker API** is designed to manage **shared expenses among multiple users in different groups**. It allows users to **create groups, add expenses, track balances, settle debts, and integrate payments via Stripe**.

### Database Models
Below is a summary of the primary models in the system:

| **Model**            | **Description**  |
|----------------------|-----------------|
| **Users**           | Stores user account details, including authentication information. |
| **Groups**          | Represents shared expense groups that users can create and join. |
| **Group Members**   | Manages user participation in different groups. |
| **Expenses**        | Stores expenses added within a group. |
| **Expense Participants** | Tracks how each expense is divided among users. |
| **Balances**        | Maintains what each user owes to another. |
| **Settlements**     | Stores records of settled debts between users. |
| **Payments**        | Handles third-party payments (e.g., Stripe transactions). |
| **Notifications**   | Sends updates to users regarding expenses, payments, and settlements. |

---
*Database Tables with Attributes and Relationships*

*Users Table*
| **Name**        | **Type**       | **Restrictions**   | **Description**                           | **Characteristics** | **Links** |
|:--------------:|:-------------:|:-----------------:|:-----------------------------------------:|:-------------------:|:---------:|
| id            | UUID          | Not Null          | Unique identifier for each user          | Primary Key        | None      |
| name          | VARCHAR(255)  | Not Null          | User's full name                         | None               | None      |
| email         | VARCHAR(255)  | Not Null, Unique  | User's email address                     | Unique             | None      |
| password_hash | TEXT          | Not Null          | Hashed password for authentication       | None               | None      |
| created_at    | TIMESTAMP     | Default NOW()     | Timestamp of user creation               | None               | None      |
| updated_at    | TIMESTAMP     | Default NOW()     | Timestamp of last update                 | None               | None      |

---
*Groups Table*
| **Name**     | **Type**       | **Restrictions**   | **Description**                 | **Characteristics** | **Links** |
|:-----------:|:-------------:|:-----------------:|:-------------------------------:|:-------------------:|:---------:|
| id         | UUID          | Not Null          | Unique identifier for each group | Primary Key        | None      |
| name       | VARCHAR(255)  | Not Null          | Group name                       | None               | None      |
| description| TEXT          | Nullable          | Description of the group         | None               | None      |
| created_by | UUID          | Not Null          | User who created the group       | Foreign Key        | References users(id) |
| created_at | TIMESTAMP     | Default NOW()     | Timestamp of group creation      | None               | None      |
| updated_at | TIMESTAMP     | Default NOW()     | Timestamp of last update         | None               | None      |

---
*Group Members Table*
| **Name**    | **Type**       | **Restrictions**   | **Description**                | **Characteristics** | **Links** |
|:----------:|:-------------:|:-----------------:|:------------------------------:|:-------------------:|:---------:|
| id        | UUID          | Not Null          | Unique identifier for group membership | Primary Key | None |
| user_id   | UUID          | Not Null          | User in the group              | Foreign Key        | References users(id) |
| group_id  | UUID          | Not Null          | Group associated with the user | Foreign Key        | References groups(id) |
| role      | VARCHAR(50)   | Default 'member'  | Role of the user in the group  | None               | None |
| joined_at | TIMESTAMP     | Default NOW()     | Timestamp when the user joined | None               | None |

---
*Expenses Table*
| **Name**       | **Type**       | **Restrictions**    | **Description**           | **Characteristics** | **Links** |
|:-------------:|:-------------:|:------------------:|:-------------------------:|:-------------------:|:---------:|
| id           | UUID          | Not Null           | Unique identifier for each expense | Primary Key | None |
| group_id     | UUID          | Not Null           | Group associated with the expense | Foreign Key | References groups(id) |
| created_by   | UUID          | Not Null           | User who created the expense | Foreign Key | References users(id) |
| amount       | NUMERIC(10,2) | Not Null, > 0      | Amount of the expense       | None               | None |
| description  | TEXT          | Not Null           | Expense details             | None               | None |
| category     | VARCHAR(100)  | Nullable           | Category of the expense     | None               | None |
| expense_type | VARCHAR(50)   | Default 'regular'  | Type of expense (regular/settlement) | None | None |
| created_at   | TIMESTAMP     | Default NOW()      | Timestamp of expense creation | None | None |
| updated_at   | TIMESTAMP     | Default NOW()      | Timestamp of last update    | None | None |

---
*Expense Participants Table*
| **Name**      | **Type**       | **Restrictions**    | **Description**                 | **Characteristics** | **Links** |
|:------------:|:-------------:|:------------------:|:------------------------------:|:-------------------:|:---------:|
| id          | UUID          | Not Null           | Unique identifier for participant | Primary Key | None |
| expense_id  | UUID          | Not Null           | Expense the user participated in | Foreign Key | References expenses(id) |
| user_id     | UUID          | Not Null           | User involved in the expense    | Foreign Key | References users(id) |
| share       | NUMERIC(10,2) | Not Null, >= 0     | Amount user is responsible for  | None | None |
| paid        | NUMERIC(10,2) | Default 0, >= 0   | Amount user has already paid   | None | None |

---
*Balances Table*
| **Name**    | **Type**       | **Restrictions**    | **Description**     | **Characteristics** | **Links** |
|:----------:|:-------------:|:------------------:|:-------------------:|:-------------------:|:---------:|
| id        | UUID          | Not Null           | Unique identifier for balance | Primary Key | None |
| group_id  | UUID          | Not Null           | Group associated with balance | Foreign Key | References groups(id) |
| user_id   | UUID          | Not Null           | User who owes money | Foreign Key | References users(id) |
| owed_to   | UUID          | Not Null           | User who is owed money | Foreign Key | References users(id) |
| amount    | NUMERIC(10,2) | Not Null, >= 0     | Amount owed | None | None |
| created_at| TIMESTAMP     | Default NOW()      | Timestamp of balance entry | None | None |
| updated_at| TIMESTAMP     | Default NOW()      | Timestamp of last update | None | None |

---
*Payments Table*
| **Name**         | **Type**       | **Restrictions**    | **Description**        | **Characteristics** | **Links** |
|:---------------:|:-------------:|:------------------:|:----------------------:|:-------------------:|:---------:|
| id             | UUID          | Not Null           | Unique identifier for payment | Primary Key | None |
| group_id       | UUID          | Not Null           | Group where payment occurred | Foreign Key | References groups(id) |
| payer_id       | UUID          | Not Null           | User who made the payment | Foreign Key | References users(id) |
| receiver_id    | UUID          | Not Null           | User who received the payment | Foreign Key | References users(id) |
| amount         | NUMERIC(10,2) | Not Null, > 0      | Amount paid | None | None |
| stripe_transaction_id | VARCHAR(255) | Unique, Nullable | Stripe transaction ID | None | None |
| stripe_payment_intent_id | VARCHAR(255) | Unique, Nullable | Stripe payment intent ID | None | None |
| payment_method | VARCHAR(50)   | Nullable           | Payment method (card, bank transfer) | None | None |
| status        | VARCHAR(20)   | Default 'pending'  | Payment status | None | None |
| created_at    | TIMESTAMP     | Default NOW()      | Timestamp of payment | None | None |
| updated_at    | TIMESTAMP     | Default NOW()      | Timestamp of last update | None | None |

---

 ## Entity Relationship Diagram (ERD)

Below is the ERD for the **Expense Tracker API**, showing all entities, attributes, relationships, and cardinality.
![Expense_Tracker_ERD](https://github.com/user-attachments/assets/4c815e02-c490-4d83-a4a1-096ce5951f58)



---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|ERD First Draft|Aqib Ilyas|3 hours| 
|Database Design|Hassan Sultan|4.5 hours| 
|Database Implementation|Hasaan Ahmed|2.5 hours| 
|Database Population and Test Scripts|Hassan Abdullah|3 hours| 
|||| 