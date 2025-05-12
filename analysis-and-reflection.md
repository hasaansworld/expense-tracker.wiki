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
---
# Hasaan Ahmed

## Future Work
There are a lot of missing features in the API itself and the client
### Login API
There's only a POST endpoint for `Users` collection which the client uses for signup but there's no endpoint for login. 
### Fix Access Control
Some endpoints need to be updated to show correct or relevant data with correct access permissions. Currently the groups endpoint returns all groups instead of only the groups the user has created or joined. Similarly, anybody can add anybody to a group without their permission. Some sort of acceptance mechanism should be added.
### Calculations on the backend
At the present the calculations are being done on the client side but they should be moved to the backend so that same logic can be called by multiple clients
### Fix caching
Caching is experiencing some issues which need to be fixed. A better solution would be to use a dedicated in-memory cache like Redis.
### Other clients
The application is most suitable for phones so mobile clients should be developed.

## Lessons Learnt
This project taught me valuable lessons on how to organise a big project for good collaboration. I learned about hypermedia which was a completely new concept for me even though I had significant experience writing APIs before. I also learned a few things about TLS and RabbitMQ through the exercise. There were numerous other small learnings throughout the course. Overall, I am glad that I had the opportunity to take this course.

## Comments about the project
The project ran into scope issues in the end. It should have been a smaller project to focus more on learning the concepts rather than doing the same thing over and over again for 15 endpoints. If the project was more lean we could have done a better job in every milestone, presenting higher quality work. In the end many things remained unfinished and not how we envisioned it in the beginning.

## Comments about the course
The course was great, a bit strict but that's fine. I am not sure if hypermedia should have been made a big deal since I haven't yet seen in my professional life but maybe it's a thing in big organizations or European ones. I am not qualified to speak on it though. I have some suggestions for improvement of the course:
- If groups need some file over email it should already be sent over email to all the groups through some automated script so they don't have to wait for it. 
- The 2-4 hour waiting for generating certificate thing for exercise 4 was weird and not at all what you would do in real life. The exercise on building an API client should be simpler because nothing is achieved by making it harder for the students in this way.
- Exercises can sometimes be too long to follow. I think some improvement can be made in how they are structured so that students don't get overwhelmed by the sheer amount of text they have to read through.
---
# Aqib Ilyas

## Future Work
The application can be considered as an MVP for a Saas product.

### Improvements
- The client could be made into a mobile app for easier installation and usage.
- The mobile app could be launched on the App Store or the Google Play Store for distribution.
- Payment plans could be added using the Stripe API for monetization and revenue generation.
- The APIs could be deployed on some Cloud, such as AWS, with its servers and databases.

## Lessons Learnt
There was a lot to learn about project architecture and how to develop the production-scale application. The programming was easy, as I have already developed APIs using Python, but this project helped me grasp a good understanding of using databases, schema design, and the use of hypermedia. 

## Comments about the project
The project was big as we had to design multiple tables, but the concepts were similar. We should have developed a very small project with only 1 or 2 features to learn and practice all the concepts taught in this course, which would have saved us time.

## Comments about the course
The course taught all the major concepts used in web development with hands-on work. The separation of sections and how each section builds up over the previous one was amazing. 

For someone new to development, this course would make them ready to take on big projects, and for those with some experience already, they could learn a lot about planning and structuring the project and documenting it.

---
# Hassan Abdullah

## Future Work

To improve the Expense Tracker API and client application, several enhancements are planned:

### Standardized Error Handling
Introduce structured error responses using a consistent format such as RFC 7807 (Problem Details for HTTP APIs). This would make client-side error parsing and debugging easier and more reliable.

### Pagination, Filtering, and Sorting
Add support for pagination and query parameters to filter and sort expenses (e.g., by category, amount, or date). This would improve performance and usability when working with larger datasets.

### Improved Authentication
Replace basic API key authentication with a more secure mechanism like JWT or OAuth2. This would allow for better session control, token revocation, and support for multiple user roles or permissions.


These improvements would increase the system's scalability, flexibility, and maintainability in future development cycles.


## Lessons learnt

Looking back, there are several things I would approach differently if I started the project again. One key lesson is the importance of better initial planning—especially when it comes to the API design and database schema. A more thorough early-stage design could have prevented some of the restructuring that had to be done later.

Another major takeaway is the value of writing modular and reusable code from the beginning. At times, I found myself repeating logic that could have been centralized into utility functions or decorators. Structuring the codebase with reusability in mind would not only reduce duplication but also make future updates easier.

I also realized that testing should not be postponed. Writing and running tests continuously as the code evolves helps catch issues early and gives more confidence during refactoring. In particular, validating the structure of Mason hypermedia responses during development would have saved time spent debugging later.

Finally, better separation of concerns—between routing, business logic, and response formatting—would make the application more maintainable and extensible. Moving forward, I’ll prioritize clean architecture and consistent documentation to support both development and collaboration.

## Comments about the project

One of the most difficult parts of the project was handling the test suite after making structural changes to the API responses. Even minor modifications to the response format or field naming—especially during the shift to more structured responses—caused multiple tests to fail. Debugging and updating those tests to reflect the new structure turned out to be more time-consuming than expected.

Another challenge was managing the dependencies between different parts of the project. A change in the database schema or response data often required updates across route handlers, schema validators, test cases, and documentation. Without a clearly modular structure in place from the start, this led to repeated adjustments.

On the easier side, once the foundational routes and models were set up, building out the rest of the CRUD functionality was relatively straightforward. Flask's routing and SQLAlchemy's ORM capabilities made it simple to extend the application. Writing schema definitions and examples for Swagger also became more intuitive as the project progressed.

## Comments about the course

The course was very well structured and provided a solid foundation for understanding RESTful APIs, hypermedia concepts, and documentation standards. Each section built up logically from the previous one, which made it easier to follow and apply new concepts in the project.

The hands-on approach, combined with the clear project milestones, helped reinforce practical skills. The introduction to tools like Swagger for API documentation and pytest for automated testing was especially useful.

Overall, this has been a very positive experience. The content was relevant, the instructions were clear, and the workload was manageable. I feel more confident in applying these concepts in future projects.

---
# Hassan Sultan

## Future Work
Based on my work in the database design and model schemas, a key improvement I would make to the RESTful API would be to ensure more efficient handling of complex relationships between entities. Implementing advanced indexing strategies and optimizing the query performance would help reduce response times for resource-heavy requests. Additionally, improving the API’s scalability by considering sharding or partitioning strategies for large data sets would be important as the user base grows. For the client application, enhancing the state management system would provide a more responsive user experience, especially when interacting with large volumes of data. This improvement is needed to maintain both the API and client application’s performance as they scale.

## Lessons Learnt
Reflecting on my work across the database design, models schemas, API implementation, and documentation, I learned the importance of clear communication and collaboration within a team. If I started the project again after completing the course, I would have focused on better defining the API's edge cases earlier in the process. I would have also placed more emphasis on writing comprehensive unit and integration tests as the project evolved, particularly in areas where complex data flows or external integrations were involved. Additionally, given my involvement in helping the team with testing, I would suggest introducing more automated testing practices earlier on to catch bugs more effectively during the development cycle.

## Comments about the project
The most challenging aspect of the project was ensuring the database design was scalable and maintained data integrity while developing the model schemas. In parallel, I helped the team with the API implementation, which posed its own challenges in ensuring seamless integration between the backend and frontend, especially around handling edge cases in data requests. While optimizing performance and ensuring comprehensive API documentation was critical, it was the testing phase that I found most rewarding as I could see the immediate impact of my contributions. Helping different team members with various tasks across the course allowed me to gain a deeper understanding of the project and resolve many of these challenges.

## Comments about the course
The course was well-structured and provided a solid foundation in RESTful API development, hypermedia concepts, and documentation standards. The logical progression of topics made it easy to understand and apply new concepts in our project. The experience with tools like Swagger for API documentation and pytest for testing, was especially valuable. Overall, the course was informative, practical, and helped build confidence in applying these concepts to future projects.

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Reflection and Feedback|Hasaan Ahmed|2 hours| 
|Reflection and Feedback|Aqib Ilyas|2 hours| 
|Reflection and Feedback|Hassan Sultan|2 hours| 
|Reflection and Feedback|Hassan Abdullah|2 hours| 
