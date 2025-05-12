# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you must include an auxiliary service that interacts with your API (and possibly the client). 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 30 points)</strong>
</summary>

<bloquote>
You can get a maximum of 30 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
Expense Tracker allows users to create groups and add expenses that can be split among group members. The app aims to simplify financial management between friends, roommates, or any group that shares expenses. Users can easily track who paid for what and know exactly how much each person owes.
The goal of this application is to eliminate the confusion and frustration of manual expense tracking by providing a digital solution where users can clearly see their financial obligations within a group. This helps avoid awkward money conversations and ensures everyone pays their fair share.

### Features
- User registration
- Creation and deletion of expense groups
- Addition of members to existing groups
- Recording of expenses with details such as amount, description, and payer
- Calculation of how expenses should be split between group members
- Storage and retrieval of group and expense data

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---
### Use Case Diagram
![Use case diagram](https://github.com/user-attachments/assets/449d81a8-1dbf-43b4-a480-e2985e029c66)

### Explanation

**1. Registration**
- Allows a user to create a new account in the system
- Entry point for new users
- Connected directly to the User actor

**2. View All Groups**
- Displays a list of all expense groups the user belongs to
- Connected directly to the User actor
- Serves as a central navigation hub for group management

**3. Create New Group**
- Allows users to establish a new expense-sharing group
- Connected directly to the User actor
- Includes functionality to set up "View One Group"

**4. View One Group**
- Shows detailed information about a specific group
- This is a central use case with multiple relationships
- Can be accessed via extension from "View All Groups"
- Includes several other use cases as part of its functionality

**5. Add Members**
- Functionality to invite/add users to a group
- Included by both "Create New Group" and "View One Group"
- Adding members is a mandatory part of group management

**6. Create Expenses**
- Allows recording new expenses within a group
- Connected directly to the User actor
- Has a bidirectional relationship with "View One Group"
- Extended from "View One Group" (can be initiated from group view)

**7. Delete Group**
- Provides functionality to remove a group from the system
- Extends "View One Group" as an optional action

### Endpoints

Use Case | HTTP Method | Endpoint | Description
-- | -- | -- | --
Registration | POST | /api/users/ | Create a new user account
View All Groups | GET | /api/groups/ | List all groups the user belongs to
Create New Group | POST | /api/groups/ | Create a new expense group
View One Group | GET | /api/groups/<group_id> | Get details of a specific group
  | GET | /api/groups/<group_id>/members/ | List all members in a specific group
  | GET | /api/groups/<group_id>/expenses/ | List all expenses for a specific group
  | GET | /api/expenses/<expense_id>/participants/ | List all participants in an expense
Delete Group | DELETE | /api/groups/<group_id> | Remove a group from the system
Add Members | POST | /api/groups/<group_id>/members/ | Add new members to a group
  | GET | /api/users/ | Get all users to add as new group members
Create Expenses | POST | /api/groups/<group_id>/expenses/ | Create a new expense in a group
  | POST | /api/expenses/<expense_id>/participants/ | Add participants to an expense


---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---
![UI layout](https://github.com/user-attachments/assets/97cb606d-c2f0-46d4-99ca-5be18bff2472)



---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

Please refer to the arrows in the diagram above to understand screen workflow.

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---
![Screen flow](https://github.com/user-attachments/assets/542a74c0-3dbb-4c35-8fef-2478e6fa7d23)


---


# Deployment


## Architecture Diagram

---
<img width="597" alt="Screenshot 2025-05-13 at 12 48 38 AM" src="https://github.com/user-attachments/assets/1bd379a0-3028-479b-93ac-e3461dde5bb6" />


---

## Tools Description

---

| Tool             | Role in Environment                                                                 |
|------------------|--------------------------------------------------------------------------------------|
| **Gunicorn**     | Application server that serves the Flask application with multiple worker processes for better performance and concurrency |
| **Supervisor**   | Process control system that monitors and automatically restarts the Gunicorn application server if it crashes |
| **NGINX**        | Web server that handles HTTP requests, serves static files, and acts as a reverse proxy to forward dynamic requests to Gunicorn |               |
| ** SQLite** | A file based database for storing application data
| **CSC Pouta**    | Cloud platform providing the virtual machine environment where the application is hosted |

### Use of Application Server
The Expense Tracker application is running on **`Gunicorn`** (Green Unicorn), a Python WSGI HTTP server specifically designed for UNIX systems.
#### Justification for choosing Gunicorn:

- Designed specifically for Python web applications
- Supports multiple worker processes for improved performance and concurrency
- Lightweight and efficient memory usage
- Compatible with WSGI-compliant applications like Flask
- Industry standard for deploying Python web applications in production

#### Configuration:

- Number of workers is configured through environment variables (`GUNICORN_WORKERS=3`)
- Worker processes run under the restricted "expenses" system user for security
- Application is started using a dedicated shell script that activates the virtual environment

### Monitor and Control System
The application uses **`Supervisor`** as the process control system to:

- Automatically start the Gunicorn server when the system boots
- Restart the application if it crashes
- Manage application logs
- Run the application with the appropriate user permissions

Supervisor is configured with the following settings:

- Automatic restart of the application if it fails
- Log redirection to dedicated log files
- Process runs as the "expenses" user rather than root for enhanced security

### Web Server
The API is served through **`NGINX`**, a high-performance web server that:

- Handles incoming HTTP requests on port 80
- Serves static files directly for improved performance
- Acts as a reverse proxy, forwarding dynamic requests to Gunicorn
- Provides protection against common web vulnerabilities
- Handles connection buffering and optimization

NGINX is configured with:

- Default server settings to prevent host spoofing
- Proper headers for proxied requests
- Connection timeouts
- Client request size limits
- Static file serving configuration

### VM
The application is deployed on a dedicated CSC Pouta Virtual Machine with:

- A dedicated system user `expenses` with restricted permissions
- Proper file ownership and permissions to enhance security
- Isolated Python virtual environment
- Dedicated application directory structure at `/opt/expenses/`
- Properly configured firewall rules allowing only necessary ports

### Deployment in the Cloud
The Expense Tracker API is successfully deployed in the **CSC Pouta** virtual machine and:

- Is accessible through a public IP address by attaching a floating IP to the instance
- Follows security best practices for cloud deployments
- Utilizes CSC Pouta's infrastructure for hosting the virtual machine

### Security Considerations

- Application runs under a dedicated system user "expenses" with minimal privileges
- File permissions are set to restrict access to sensitive files
- NGINX acts as a security layer between the internet and the application
- Web server protects against common HTTP-based attacks
- Logs are properly managed and stored for monitoring and debugging

### Maintenance Procedures
To update the application:

- Pull the latest code with the "expenses" user
- Install any new dependencies in the virtual environment
- Restart the Gunicorn process using Supervisor
- Monitor logs for any errors or issues

To monitor the application:

- Check Supervisor status: `sudo supervisorctl status`
- View application logs in `/opt/expenses/logs/`
- Monitor NGINX logs for HTTP-related issues

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Client Development|Aqib Ilyas|12 hours| 
|Diagrams and Client Design|Hassan Sultan|6 hours| 
|Bug Fixes and Documentation Updates|Hassan Abdullah|8 hours| 
|Deployment on CSC VM|Hasaan Ahmed|15 hours| 