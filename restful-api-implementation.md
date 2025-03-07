# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 20 points)</strong>
</summary>

<bloquote>
You can get a maximum of 20 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

| Resource name | Resource URL | Resource description | Supported Methods | Implemented |
|---------------|--------------|----------------------|-------------------|-------------|
| UserCollection | `/users` | Collection of User objects | GET, POST | ✅ |
| UserItem | `/users/{user_id}` | Individual User object | GET, PUT, DELETE | ✅ |
| GroupCollection | `/groups` | Collection of Group objects | GET, POST | ✅ |
| GroupItem | `/groups/{group_id}` | Individual Group object | GET, PUT, DELETE | ✅ |
| GroupMemberCollection | `/groups/{group_id}/members` | Collection of GroupMember objects in a group | GET, POST | ✅ |
| GroupMemberItem | `/groups/{group_id}/members/{user_id}` | Individual GroupMember object | DELETE | ✅ |
| ExpenseCollection | `/groups/{group_id}/expenses` | Collection of Expense objects in a group | GET, POST | ✅ |
| ExpenseItem | `/expenses/{expense_id}` | Individual Expense object | GET, PUT, DELETE | ✅ |
| ExpenseParticipantCollection | `/expenses/{expense_id}/participants` | Collection of ExpenseParticipant objects in an expense | GET | ✅ |

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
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
Writing tests with 90%+ code coverage was a challenge. The most common challenge we ran into was getting the correct flask_app context for tests to run against. The most common errors we caught using testing were missing input validations and logical errors in the business logic. Input validation was fixed by writing json schemas for models and validating input against that schema.

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

The API follows REST principles effectively. For **addressability**, each resource has a clear URL, like `/users/{user_id}` and `/groups/{group_id}/expenses`, making resources directly accessible by their unique identifiers. The API offers a **uniform interface** by using standard HTTP methods consistently - GET retrieves resources (like fetching all users with `GET /users`), POST creates new resources (such as adding a group member with `POST /groups/{group_id}/members`), PUT updates existing ones (like modifying user details with `PUT /users/{user_id}`), and DELETE removes resources (such as removing expenses with `DELETE /expenses/{expense_id}`). **Statelessness** is maintained because each request contains all necessary information to process it. For example, authentication is handled via API keys in each request rather than server-side sessions, and the `require_api_key` decorator validates authorization for each protected operation independently. This design makes the API predictable, scalable, and easy to use.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

The Expense Tracker API uses custom URL converters to change URL parameters into database objects automatically. This makes our code cleaner and easier to maintain.

When a user makes a request to `/users/abc-123`, the UserConverter finds the user with UUID "abc-123" in the database. If found, it passes the complete User object to our handler method. If not found, it returns a 404 error right away.

All our URL parameters use converters. For example, `/users/{user_id}` uses UserConverter to find users by UUID, `/groups/{group_id}` uses GroupConverter to find groups, and `/expenses/{expense_id}` uses ExpenseConverter to find expenses.

This approach has some great benefits. It removes duplicate code since we don't have to look up objects in each handler method. It also makes error handling consistent. If a resource doesn't exist, a 404 error happens in the converter instead of having different error handling in various places.

There are some downsides too. Each converter runs a database query, which could affect performance. The URL routing becomes tied to our database models, creating tighter coupling. And the automatic conversion might confuse new developers who aren't familiar with this pattern.

Overall, we chose to use converters for all parameters because they make our resource code cleaner, ensure resources exist before running handler code, provide consistent 404 errors, and let us work directly with objects rather than just IDs.

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---
The API uses JSON schemas to validate incoming data before processing requests. Each model has a `get_schema()` method that defines validation rules, making the approach consistent across the application. Here's a breakdown of the schemas and validation decisions:

#### User Schema
```python
{
    "type": "object",
    "required": ["name", "email", "password_hash"],
    "properties": {
        "name": {"type": "string"},
        "email": {"type": "string", "format": "email"},
        "password_hash": {"type": "string"},
    },
}
```

- **All fields required**: Name, email, and password are essential for user creation
- **Email format validation**: Uses JSON Schema's built-in email format validation
- **No length restrictions**: Keeps the schema simple while relying on database constraints for additional validation

#### Group Schema
```python
{
    "type": "object",
    "required": ["name"],
    "properties": {"name": {"type": "string"}},
}
```

- **Only name required**: Description is optional for flexibility
- **Minimal validation**: Keeps group creation simple with just the essential field

#### Expense Schema
```python
{
    "type": "object",
    "required": ["amount", "description"],
    "properties": {
        "amount": {"type": "number", "minimum": 0},
        "description": {"type": "string"},
    },
}
```

- **Amount validation**: Ensures positive numbers only with `minimum: 0`
- **Description required**: Forces users to document what the expense was for
- **Category optional**: Allows flexibility in categorization

#### ExpenseParticipant Schema
```python
{
    "type": "object",
    "required": ["user_id", "share"],
    "properties": {
        "user_id": {"type": "string"},
        "share": {"type": "number", "minimum": 0},
    },
}
```

- **User ID and share required**: These are the minimum needed fields
- **Positive share values**: Prevents negative contributions with `minimum: 0`
- **Paid amount optional**: Allows tracking who has paid their share separately

The schemas focus on essential validations while keeping the design simple. We've chosen to validate only what's necessary at the API level, with additional constraints enforced by the database models. This approach balances flexibility with data integrity and provides clear error messages when validation fails.

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

The API implements caching for read operations (GET methods) to improve performance and reduce database load. Here's a breakdown of the caching decisions for each endpoint:

#### UserCollection.get
```python
@cache.cached(timeout=60)
def get(self):
    """Get all users"""
```

- **Cache duration: 60 seconds**
- **Rationale**: User data changes less frequently than expense or group data. A longer cache time (1 minute) provides better performance without significant staleness risk.
- **Manual clearing**: Cache is cleared when users are created, updated, or deleted.

#### UserItem.get
```python
@cache.cached(timeout=60)
def get(self, user):
    """Get user details"""
```

- **Cache duration: 60 seconds**
- **Rationale**: Individual user data changes infrequently, so a longer cache time is appropriate.
- **Manual clearing**: Cache is cleared when the specific user is updated or deleted.

#### GroupCollection.get
```python
@cache.cached(timeout=30)
def get(self):
    """Get all groups"""
```

- **Cache duration: 30 seconds**
- **Rationale**: Groups change more frequently than users but less than expenses. A moderate cache duration balances performance and data freshness.
- **Manual clearing**: Cache is cleared when groups are created, updated, or deleted.

#### GroupItem.get
```python
@cache.cached(timeout=30)
def get(self, group):
    """Get group details"""
```

- **Cache duration: 30 seconds**
- **Rationale**: Same as for group collection - moderate cache duration balances performance with freshness.
- **Manual clearing**: Cache is cleared when the specific group is updated or deleted.

#### GroupMemberCollection.get
```python
@cache.cached(timeout=30)
def get(self, group):
    """Get all members of a group"""
```

- **Cache duration: 30 seconds**
- **Rationale**: Group membership changes occasionally but not frequently. 30 seconds provides good performance while ensuring membership changes propagate within a reasonable time.
- **Manual clearing**: Cache is cleared when members are added or removed from the group.

#### ExpenseCollection.get
```python
@cache.cached(timeout=30)
def get(self, group):
    """Get all expenses in a group"""
```

- **Cache duration: 30 seconds**
- **Rationale**: Expenses may be added frequently in active groups, but 30 seconds is a reasonable compromise between performance and data freshness.
- **Manual clearing**: Cache is cleared when expenses are created, updated, or deleted in the group.

#### ExpenseItem.get
```python
@cache.cached(timeout=30)
def get(self, expense):
    """Get expense details"""
```

- **Cache duration: 30 seconds**
- **Rationale**: Individual expense details may be updated as participants pay their shares. A 30-second cache ensures moderate freshness.
- **Manual clearing**: Cache is cleared when the specific expense is updated or deleted.

#### ExpenseParticipantCollection.get
```python
@cache.cached(timeout=30)
def get(self, expense):
    """Get all participants in an expense"""
```

- **Cache duration: 30 seconds**
- **Rationale**: Participant data might change as people pay their shares, so a moderate cache time is appropriate.
- **Manual clearing**: Cache is cleared when the expense or its participants are updated or deleted.

#### Manual Cache Clearing

The API implements manual cache clearing in the following scenarios:

1. **Create operations**: When a new resource is created, the collection cache is invalidated
   ```python
   cache.delete("users")  # After creating a user
   ```

2. **Update operations**: When a resource is updated, both the specific resource cache and related collection caches are cleared
   ```python
   cache.delete(f"users/{user.uuid}")  # Clear specific user cache
   cache.delete("users")  # Clear users collection cache
   ```

3. **Delete operations**: Similar to updates, both specific and collection caches are cleared
   ```python
   cache.delete(f"expenses/{expense.uuid}")  # Clear specific expense cache
   cache.delete(f"groups/{expense.group.uuid}/expenses")  # Clear group's expenses collection
   ```

4. **Relationship changes**: When relationships change, related caches are cleared
   ```python
   # When adding a member to a group
   cache.delete(f"groups/{group.uuid}/members")
   cache.delete(f"groups/{group.uuid}")
   ```

This approach ensures that cached data remains fresh enough for typical usage patterns while significantly reducing database load for read-heavy operations.

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

We use an API key-based authentication system where each key is associated with a specific user. Keys are transmitted via the `X-API-Key` HTTP header and only their SHA-256 hashes are stored in the database.

## Authentication Requirements (Selected Examples)

| Resource | Method | Authentication | Restriction |
|----------|--------|----------------|------------|
| User Creation | POST /users | Public | None |
| User Update | PUT /users/{id} | Required | Self only |
| Group Creation | POST /groups | Required | Any authenticated user |
| Group Update | PUT /groups/{id} | Required | Admin only |
| View Expenses | GET /expenses/{id} | Public | None |
| Create Expense | POST /groups/{id}/expenses | Required | Group members only |
| Update Expense | PUT /expenses/{id} | Required | Creator only |
| Delete Expense | DELETE /expenses/{id} | Required | Creator or admin |

#### Key Authentication Decisions

- All operations require authentication to prevent unauthorized changes
- Role-based restrictions enforce group admin privileges and creator ownership
- Users can only modify their own account data

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Resource Endpoints|Hasaan Ahmed|32 hours| 
|Endpoint Design|Aqib Ilyas|6 hours| 
|Testing|Hassan Sultan|8 hours| 
|Formatting|Hassan Abdullah|5 hours| 


