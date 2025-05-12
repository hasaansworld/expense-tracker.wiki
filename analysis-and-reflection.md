# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>

</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

### Hasaan Ahmed
:pencil2: write here
### Aqib Ilyas
:pencil2: write here
### Hassan Sultan
:pencil2: write here
### Hassan Abdullah
:pencil2: write here
## Future Work

To improve the Expense Tracker API and client application, several enhancements are planned:

### Standardized Error Handling
Introduce structured error responses using a consistent format such as RFC 7807 (Problem Details for HTTP APIs). This would make client-side error parsing and debugging easier and more reliable.

### Pagination, Filtering, and Sorting
Add support for pagination and query parameters to filter and sort expenses (e.g., by category, amount, or date). This would improve performance and usability when working with larger datasets.

### Improved Authentication
Replace basic API key authentication with a more secure mechanism like JWT or OAuth2. This would allow for better session control, token revocation, and support for multiple user roles or permissions.


These improvements would increase the system's scalability, flexibility, and maintainability in future development cycles.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

### Hasaan Ahmed
:pencil2: write here
### Aqib Ilyas
:pencil2: write here
### Hassan Sultan
:pencil2: write here
### Hassan Abdullah
:pencil2: write here
## Lessons Learnt

Looking back, there are several things I would approach differently if I started the project again. One key lesson is the importance of better initial planning—especially when it comes to the API design and database schema. A more thorough early-stage design could have prevented some of the restructuring that had to be done later.

Another major takeaway is the value of writing modular and reusable code from the beginning. At times, I found myself repeating logic that could have been centralized into utility functions or decorators. Structuring the codebase with reusability in mind would not only reduce duplication but also make future updates easier.

I also realized that testing should not be postponed. Writing and running tests continuously as the code evolves helps catch issues early and gives more confidence during refactoring. In particular, validating the structure of Mason hypermedia responses during development would have saved time spent debugging later.

Finally, better separation of concerns—between routing, business logic, and response formatting—would make the application more maintainable and extensible. Moving forward, I’ll prioritize clean architecture and consistent documentation to support both development and collaboration.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---


### Hasaan Ahmed
:pencil2: write here
### Aqib Ilyas
:pencil2: write here
### Hassan Sultan
:pencil2: write here
### Hassan Abdullah
:pencil2: write here
## Comments about the project

One of the most difficult parts of the project was handling the test suite after making structural changes to the API responses. Even minor modifications to the response format or field naming—especially during the shift to more structured responses—caused multiple tests to fail. Debugging and updating those tests to reflect the new structure turned out to be more time-consuming than expected.

Another challenge was managing the dependencies between different parts of the project. A change in the database schema or response data often required updates across route handlers, schema validators, test cases, and documentation. Without a clearly modular structure in place from the start, this led to repeated adjustments.

On the easier side, once the foundational routes and models were set up, building out the rest of the CRUD functionality was relatively straightforward. Flask's routing and SQLAlchemy's ORM capabilities made it simple to extend the application. Writing schema definitions and examples for Swagger also became more intuitive as the project progressed.



---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

### Hasaan Ahmed
:pencil2: write here
### Aqib Ilyas
:pencil2: write here
### Hassan Sultan
:pencil2: write here
### Hassan Abdullah
:pencil2: write here
## Comments about the course

The course was very well structured and provided a solid foundation for understanding RESTful APIs, hypermedia concepts, and documentation standards. Each section built up logically from the previous one, which made it easier to follow and apply new concepts in the project.

The hands-on approach, combined with the clear project milestones, helped reinforce practical skills. The introduction to tools like Swagger for API documentation and pytest for automated testing was especially useful.

Overall, this has been a very positive experience. The content was relevant, the instructions were clear, and the workload was manageable. I feel more confident in applying these concepts in future projects.


---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 
