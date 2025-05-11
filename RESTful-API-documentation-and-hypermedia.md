# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must modify their API to use hypermedia following REST principles and document their RESTful API. The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand connectedness and/or hypermedia</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is recommended that all your resources are connected (linking to other resources). <strong>Anyhow, you cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 3. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 15 points)</strong>
</summary>

<bloquote>
You can get a maximum of 15 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Hypermedia
## Resource relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Include a state diagram of your application, with all the application states. Each resource must be an application state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/">draw.io or <a href="https://www.lucidchart.com/">lucidchart</a> to create the diagrams. You have an example in the following image

<img src="https://github.com/user-attachments/assets/83cec273-7437-441c-9abe-fadac56bdae0" alt="state_transition" width="600"/>

![WhatsApp Image 2025-05-12 at 00 02 29](https://github.com/user-attachments/assets/c7a56fdd-7b47-46ea-b28b-2285f50e1258)

![WhatsApp Image 2025-05-12 at 00 02 29](https://github.com/user-attachments/assets/83cec273-7437-441c-9abe-fadac56bdae0)


</bloquote>

</details>

---

:pencil2: *Draw here your state machine diagram*

This diagram illustrates the application states in our RESTful API. Each resource represents an application state, and transitions between them are navigable via hypermedia controls included in the `_links` attribute of each resource representation.

Transitions are based on actual implemented functionality in our codebase (`GET`, `POST`, `PUT`, `DELETE`) and follow REST principles.

![Hypermedia State Diagram](https://github.com/user-attachments/assets/7536534c-f0fa-422b-bd19-adb3ffc8282b)

---
## Hypermedia implementation 

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code of the RESTful API incorporating hypermedia. The source coude should be documented using the same quality criteria in Deliverable 3. Please, remember to include original source if you have not written the code (even if you have used an AI).</li>
	<li>Necessary scripts to run your server</li>
	<li>The README.md file with all the information described in the Deliverable 3. </li>
</ol></bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing using hypermedia
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*



### Overview

We implemented functional testing using `pytest` to ensure that:

- All supported methods (`GET`, `POST`, `PUT`, `DELETE`) behave as expected
- Responses include correct `_links` and reflect current resource state
- Invalid input and unauthorized access are properly handled

### Key Tests

- Create, update, delete expenses and groups
- Follow hypermedia from group to expense to participants
- Handle missing fields (e.g., description) with `400 Bad Request`
- Confirm invalid routes return `404 Not Found`
- Ensure protected methods require API key

### Errors Detected and Solved

| Issue | Cause | Fix |
|-------|-------|-----|
| 500 Internal Error | Missing key in request body | Added field validation |
| 405 Method Not Allowed | Wrong HTTP method | Defined allowed methods explicitly |
| 404 Not Found | Nonexistent resource ID | Error handling implemented |

All test cases include comments and are located in `/tests`. Scripts for generating sample data are included via the `flask testgen` CLI command.


---
## Justification on Hypermedia Implementation

### Media Type

- **Media type**: `application/vnd.mason+json`
- **Reasoning**: We chose Mason because it is a lightweight yet expressive hypermedia format built on top of `application/json`. Unlike HAL or Siren, Mason provides native support for defining action affordances (`@controls`) with schemas, making it easier to build self-descriptive APIs without additional tooling overhead.

---

### Link Relations and Semantic Controls

Our API uses `@controls` to expose all available actions to clients. These include standard relations (like `self`, `add`, `delete`, `update`) and some custom relations where needed for application-specific flows (like `participants`, `members`, etc.).

#### Control Breakdown

| Relation      | Used In                         | Purpose                                              |
|---------------|----------------------------------|------------------------------------------------------|
| `self`        | All resources                    | Canonical reference to the resource                  |
| `add`         | Collections (groups, members)    | Create new resource (includes JSON schema)          |
| `delete`      | Users, Groups, Expenses          | Delete the given resource                           |
| `update`      | Users, Groups, Expenses          | Modify the given resource                           |
| `members`     | Group objects                    | Link to the group's members collection              |
| `expenses`    | Group objects                    | Link to the group's expenses                        |
| `participants`| Expense objects                  | Link to participants of the expense                 |
| `user`        | Member/Participant objects       | Link to the associated user profile                 |

Each `@control` entry includes:

- `href`: URL to invoke the action  
- `method`: HTTP method (`GET`, `POST`, `PUT`, `DELETE`)  
- `encoding`: Always `json`  
- `schema`: JSON Schema for validating request bodies (for `POST`/`PUT`)

---

### Connectedness

We achieve full connectedness by exposing every navigable transition in the application as a hypermedia control using Mason. For example:

- A **group** exposes controls to list `expenses` and `members`.
- An **expense** exposes controls to `update`, `delete`, or `view participants`.
- Each **participant/member** includes controls to view or delete the associated user profile.

This structure ensures:

- Clients can discover functionality dynamically without hardcoding routes.
- The system is forward-compatible — changes to URLs won’t break clients using the controls.
- Actions are consistently documented with `@controls` and backed by schema definitions.




##  Example Hypermedia Responses

Below are real JSON responses returned by our API, showing how `@controls` are used for hypermedia-driven interactions.

###  GET `/groups/`
```json
{
  "groups": [
    {
      "id": "26882fe5-b10c-4ef6-8c8f-b4e80223e00f",
      "name": "Friends Group",
      "description": "Shared activities",
      "@controls": {
        "self": {
          "href": "/groups/26882fe5-b10c-4ef6-8c8f-b4e80223e00f"
        },
        "expenses": {
          "href": "/groups/26882fe5-b10c-4ef6-8c8f-b4e80223e00f/expenses/",
          "method": "GET"
        },
        "members": {
          "href": "/groups/26882fe5-b10c-4ef6-8c8f-b4e80223e00f/members/",
          "method": "GET"
        }
      }
    }
  ],
  "@controls": {
    "self": {
      "href": "/groups/"
    },
    "add": {
      "href": "/groups/",
      "method": "POST",
      "encoding": "json",
      "schema": {
        "type": "object",
        "required": ["name"],
        "properties": {
          "name": { "type": "string" },
          "description": { "type": "string" }
        }
      }
    }
  }
}
```

---

###  GET `/groups/<group:group>`
```json
{
  "id": "26882fe5-b10c-4ef6-8c8f-b4e80223e00f",
  "name": "Friends Group",
  "description": "Shared activities",
  "created_by": "user-uuid-1",
  "@controls": {
    "self": { "href": "/groups/26882fe5-b10c-4ef6-8c8f-b4e80223e00f" },
    "update": {
      "href": "/groups/26882fe5-b10c-4ef6-8c8f-b4e80223e00f",
      "method": "PUT",
      "encoding": "json",
      "schema": {
        "type": "object",
        "properties": {
          "name": { "type": "string" },
          "description": { "type": "string" }
        }
      }
    },
    "delete": {
      "href": "/groups/26882fe5-b10c-4ef6-8c8f-b4e80223e00f",
      "method": "DELETE"
    },
    "members": {
      "href": "/groups/26882fe5-b10c-4ef6-8c8f-b4e80223e00f/members/",
      "method": "GET"
    },
    "expenses": {
      "href": "/groups/26882fe5-b10c-4ef6-8c8f-b4e80223e00f/expenses/",
      "method": "GET"
    }
  }
}
```

---

###  GET `/expenses/<expense:expense>`
```json
{
  "id": "expense-uuid-123",
  "description": "Dinner",
  "amount": 120.0,
  "category": "Food",
  "created_by": "user-uuid-1",
  "@controls": {
    "self": { "href": "/expenses/expense-uuid-123" },
    "update": {
      "href": "/expenses/expense-uuid-123",
      "method": "PUT",
      "encoding": "json",
      "schema": {
        "type": "object",
        "required": ["amount", "description"],
        "properties": {
          "amount": { "type": "number" },
          "description": { "type": "string" },
          "category": { "type": "string" }
        }
      }
    },
    "delete": {
      "href": "/expenses/expense-uuid-123",
      "method": "DELETE"
    },
    "participants": {
      "href": "/expenses/expense-uuid-123/participants/",
      "method": "GET"
    }
  }
}
```


---

###  GET `/expenses/<expense:expense>/participants/`
```json
{
  "participants": [
    {
      "id": "part-uuid-1",
      "user_id": "user-uuid-1",
      "share": 40.0,
      "paid": 60.0,
      "balance": 20.0,
      "@controls": {
        "user": {
          "href": "/users/user-uuid-1",
          "method": "GET"
        }
      }
    }
  ],
  "@controls": {
    "self": {
      "href": "/expenses/expense-uuid-123/participants/"
    },
    "add": {
      "href": "/expenses/expense-uuid-123/participants/",
      "method": "POST",
      "encoding": "json",
      "schema": {
        "type": "object",
        "required": ["user_id", "share"],
        "properties": {
          "user_id": { "type": "string" },
          "share": { "type": "number" },
          "paid": { "type": "number" }
        }
      }
    }
  }
}
```

---

###  GET `/users/<user:user>`
```json
{
  "id": "user-uuid-1",
  "name": "Alice",
  "email": "alice@example.com",
  "@controls": {
    "self": { "href": "/users/user-uuid-1" },
    "update": {
      "href": "/users/user-uuid-1",
      "method": "PUT",
      "encoding": "json",
      "schema": {
        "type": "object",
        "properties": {
          "name": { "type": "string" },
          "email": { "type": "string" }
        }
      }
    }
  }
}
```
---

 ### GET /groups/<group_uuid>/members/

 ```json
{
  "members": [
    {
      "id": "a575b1a0-fa5a-46e3-9e64-d82a61677aeb",
      "user_id": "a1159d9d-910f-46fe-9d73-d8e692a03b16",
      "group_id": "26882fe5-b10c-4ef6-8c8f-b4e80223e00f",
      "role": "admin",
      "joined_at": "2025-05-10T11:01:51.801722",
      "user_name": "Alice",
      "@controls": {
        "self": {
          "href": "/groups/26882fe5-b10c-4ef6-8c8f-b4e80223e00f/members/a1159d9d-910f-46fe-9d73-d8e692a03b16"
        },
        "delete": {
          "href": "/groups/26882fe5-b10c-4ef6-8c8f-b4e80223e00f/members/a1159d9d-910f-46fe-9d73-d8e692a03b16",
          "method": "DELETE"
        },
        "user": {
          "href": "/users/a1159d9d-910f-46fe-9d73-d8e692a03b16",
          "method": "GET"
        }
      }
    }
  ],
  "@controls": {
    "self": {
      "href": "/groups/26882fe5-b10c-4ef6-8c8f-b4e80223e00f/members/"
    },
    "add": {
      "href": "/groups/26882fe5-b10c-4ef6-8c8f-b4e80223e00f/members/",
      "method": "POST",
      "encoding": "json",
      "schema": {
        "type": "object",
        "required": ["user_id"],
        "properties": {
          "user_id": { "type": "string" },
          "role": { "type": "string" }
        }
      }
    }
  }
}
```


---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---


:pencil2: <em>Put the link to your API documentation here</em>


[View Swagger/OpenAPI Documentation](https://github.com/hasaansworld/expense-tracker/blob/api-fix/docs/expense_tracker_openapi.yaml)
---

## Resources allocation
| **Task**                           | **Student**                  | **Estimated time** |
|:----------------------------------:|:-----------------------------:|:------------------:|
| Hypermedia implementation & design | Hassan Abdullah              | 6 hours            |
| API testing & functional coverage  | Aqib Ilyas                   | 5.5 hours          |
| Swagger/OpenAPI documentation      | Muhammad Hassan Sultan       | 5 hours            |
| State diagram and wiki integration | Hasaan Ahmed                 | 6 hours          |
