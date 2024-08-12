# 1. Intruduction
## 1.1 Purpose
NexClass is being developed as an innovative and comprehensive web application with the mission of taking the educational learning methods into new ways with technologies connecting individuals with a diverse disposition of qualified educators. The primary objective of NexClass is to create a versatile platform that addresses the evolving needs of learners across all age groups and backgrounds, offering access to expert instruction in academic subjects, music, fitness, professional development, and beyond.

Nowadays in an increasingly digital world, the demand for flexible and personalized learning experiences has grown significantly. NexClass is designed to meet this demand by providing a user-friendly interface that allows learners to easily search for, compare, and engage with instructors who match their specific educational needs and preferences. Whether users are seeking to improve their academic performance, develop a new skill, or pursue a passion, NexClass offers a one-stop solution that makes the process of finding and booking the right educational services way more efficient.

Furthermore, NexClass is not only focused on the needs of learners but also on empowering educators. The platform offers teachers and instructors a dynamic and scalable environment to showcase their expertise, they can manage their schedules, and connect with a bigger audience. By facilitating these connections, NexClass aims to increase the accessibility and quality of education, breaking down geographical barriers and providing opportunities for continuous learning and growth.

The software is being developed with a strong emphasis on security, reliability, and simplicity of use. It utilizes the latest technology to ensure a smooth and efficient user experience while maintaining the highest standards of data protection and privacy. The ultimate goal of NexClass is to become the go-to platform for anyone seeking educational services, whether they are looking to excel academically, master a new skill, or enrich their lives through learning.

## 1.2 Scope
The scope of the NexClass software is defined by its development as a web-based application designed to connect individuals with a wide group of educational services. The primary software product to be produced is NC, an innovative platform that makes the interaction between learners and educators a lot easier. This software is intended to serve as a comprehensive marketplace where users can search for, compare, and book sessions with qualified instructors across various fields, including academic subjects, arts, fitness, and professional skills.

NC will offer a range of functionalities aimed at increasing both the learner’s and educator’s experiences. It will allow users to create and manage profiles, search for educators based on specific criteria, and schedule sessions through an integrated booking system. Additionally, the platform will support secure payment processing and provide a virtual learning environment where real-time interactions can take place, complete with tools for communication, resource sharing, and progress tracking. To maintain high standards of quality, NC will also include a feedback and rating system, enabling users to evaluate their experiences and make informed choices.

The application of NC is inclusive with everyone, targeting a diverse user base that spans different age groups and learning needs. For learners, the platform offers the flexibility to access a wide variety of educational services in one place, making learning more accessible, personalized, and convenient. For educators, NC provides a powerful tool to manage their services, expand their reach, and interact with students in an organized and efficient manner. The platform’s objectives include access to quality education, enhancing the personalization of learning experiences, and supporting the professional development of educators. The ultimate goal is to establish NC as a leading platform in the educational sector, continuously improving to meet the evolving needs of its users.

This scope aligns with higher-level specifications and system requirements, ensuring that NC is developed with a focus on scalability, security, and user satisfaction. The software will be built using the latest technologies to guarantee a smooth and efficient user experience while maintaining the highest standards of data protection and privacy. By adhering to these principles, NC aims to become a trusted and essential tool in the education.

## 1.3 Product Overview
### 1.3.1 Product perspetive
**System interfaces:**
* Integration with AI-based recommendation engines: Connection with AI platforms to suggest personalized courses, instructors, or resources based on user preferences and behaviors.

**User interfaces:**
* Personalized control panel: For both students and educators, with profile management options, course search, and progress tracking.
* Search Engine and Filters: So students can find instructors based on specific criteria such as subjects, qualifications, availability, and cost.
* Reservation system: Interface to schedule sessions, with integrated calendar and notifications.
* Feedback and ratings: Spaces for users to leave reviews and ratings of the instructors and sessions.

**Hardware interfaces:**
NCs will have compatibility with: 
* Desktop devices: PCs and laptops that run modern web browsers.
* Mobile devices: which can also run modern browsers.

**Software interfaces:**
* Database: allowing SQL queries through Python models. This makes database abstraction easier.
* Templates and Rendering: To render dynamic views, allowing server data to be displayed on the frontend in an interactive and stylized way.
* Django Admin: Leverage the Django admin panel to manage data models, users, and dynamic content, allowing system administrators to perform management tasks without needing to intervene in the code.
* Django Authentication System: Use of the Django authentication system for user management, including functionalities such as login, registration, password recovery, and access permissions based on groups or roles.

**Communications interfaces:**
* Email: Django Email Framework: NC could use the Django email system to send notifications, reservation confirmations, and reminders to users.
* IA chat-bot: The use of artificial intelligence to create a chat bot that interacts with the user in a dynamic and interactive way. Possibly using Chatgpt API.
	
**Memory:**
Temporarily store user and session data to improve performance and reduce loading times. in addition to efficient management of storage and loading of files shared during sessions, such as documents, presentations, and videos.

**Operations:**
* Logging in and out: Django Authentication System: NC could use Django's built-in authentication system to securely manage user login and logout.
* Reservation and cancellation: Management of the life cycle of reservations, including creation, modification, and cancellation.
* Real-time monitoring: Monitor performance and activity in real time to ensure stable service.
* Error Handling: Failure recovery system, including friendly error messages and automatic retry procedures.

**Site adaptation requirements:**
* Adaptation to Different Devices: The site must be optimized to adapt to different screen sizes and devices (desktop, tablets, mobile) using a responsive design.
* Multi-Browser Support: Ensure compatibility with major browsers (Chrome, Firefox, Safari, Edge)
* Personalization: Possibility of customizing the user experience according to the specific needs of educators or educational institutions.
* Scalability: The system design will allow its scalability to handle an increasing number of users and sessions without compromising performance.

![image](https://github.com/user-attachments/assets/f6f49335-8c0e-4f14-a530-5581352a20e8)

### 1.3.2 Product funtions
**Profile Management:**
* Users can create and manage their profiles, including updating personal information, preferences, and privacy settings.
* Educators can add information about their skills, experience, and availability.

**Search and Comparison of Educators:**
* Users can search for educators based on various criteria such as subject, location, availability, qualifications, and price.
* NC  will provide tools to compare different educators based on these criteria, allowing users to make informed decisions.
* Artificial intelligence: if the student has problems finding his tutor, the use of a chatbot with AI will facilitate the comparison process.

**Reservation System:**
* Users can book sessions with educators directly through the platform, selecting the time, date, and duration of the session.
* Educators can accept or reject booking requests, and manage their calendar efficiently.

**Feedback and Rating System:**
* Users can leave feedback and rate educators after each session, which helps maintain the quality of educational offerings on the platform.
* Educators can also rate the experience with students.

**Notifications and Reminders:**
* Sending push notifications and reminders for upcoming sessions, profile updates, or new messages on the platform.

### 1.3.3 User characteristics
**Students:**

* **Age and Educational Level:**
* * Variety of age groups, from young students at basic school levels to adults seeking continuing or professional education.
* * Diverse educational level, ranging from basic education to advanced or specialized levels.
* **Experience:**
* * All types of students with different experiences, from the newest to people with more experience who require some specific information.

**Educators:**

* **Training and Professional Experience:**
* * Educators with diverse professional experience and academic training, who can range from recent graduates to professionals with years of experience in their field.
* **Competencies:**
* * Educators are expected to have an intermediate to advanced level of competence in their field to manage the high quality of the service, especially in managing their profile, scheduling sessions, and using virtual teaching tools.
* **Motivations:**
* * Educators are looking for platforms that allow them to expand their reach, efficiently manage their time, and offer high-quality educational services.

### 1.3.4 Limitations
**Hardware limitations:**
* Minimum Hardware Requirements for Users: NC must run efficiently on a wide range of user devices, including personal computers, tablets, and mobile phones. So that the majority of the population can easily access this resource.

* Server Requirements: The server where NC is deployed must have sufficient processing capacity, memory, and storage to handle user traffic, transactions, and continuous operation without interruptions.

**Parallel Operation:**
* Horizontal Scalability: The platform must be able to handle multiple operations simultaneously, to handle data in real time and that the communication between the database, user, artificial intelligence and the system itself is adequate and there is no loss of data. so they will require optimizations in the code and infrastructure to maintain performance.

* Data Synchronization: Ensuring data consistency in parallel operations (such as multiple simultaneous requests) can represent a technical challenge and must be handled carefully to avoid inconsistencies.

**Audit Functions:**
* The system must record the actions carried out by the people who interact with the system, and be able to control any attempt at sabotage or improper action within the program.

**Control Functions:**
* Access Control: Limitations in the access control system may arise due to the need to balance security with ease of use, ensuring that unauthorized users do not access sensitive information or functionality.

* Supervision and Administration: System administrators may be limited in their ability to perform certain actions due to internal policies or the complexity of the platform control system. This is to ensure that the data is safe from anyone, no matter how important their rank is within the project.

* Uploading and Downloading Educational Materials: If users upload or download files, such as documents or videos, handshake protocols ensure that these files are transferred without errors. 

**Quality Requirements:**
* Reliability: NC must offer high reliability with the user to keep data secure and the software efficient. However, there may be limitations due to reliance on third-party services such as artificial intelligence. 

* Testing and Validation: The software must undergo rigorous quality tests, so that the final product has the appropriate quality standards.

**Criticality of the Application:**
* Continuous Availability: The platform must be available continuously and the reliability of the data must be correct so that people can learn the things they really need to learn and not other things.

**Physical/Mental Considerations:**
* Cognitive Loads: The user interface should be intuitive to minimize cognitive load, but this could be limited by the need to include a large number of functionalities and options in the platform.

##1.4 Definitions
NC: NexClass

# References
**Sample Input/Output Formats, Descriptions of Cost Analysis Studies, or Results of User Surveys:**
* Sample Input/Output Formats: 
* User Registration Form: Fields such as name, email address, password, and learning preferences.
* Educator Search: Search criteria such as subject, location, availability, and price range.
* Booking Confirmation: Booking summary details, including educator name, session date and time, and cost.
* Output: Examples of expected results, such as the list of educators that match the search criteria and the reservation confirmation that the user receives after completing a transaction.

**Descriptions of Cost Analysis Studies:**
* Development Costs: Estimates of the costs associated with the initial development of the platform, including software development costs, server infrastructure, and software licenses. (In this case, for the moment we will only have the cost of the artificial intelligence that we want to implement)
* Operating Costs: Recurring expenses for the maintenance and operation of the platform, such as server costs, technical support, and security updates. (In this case we do not observe any cost)
* Profitability Study: NexCLass is a non-profit organization so it does not expect profitability

**Results of User Surveys:**
* Survey of Potential Users: Results of surveys conducted with potential students and educators about the desired features of an online education platform.
* Feedback on Prototypes: User opinions on test versions of the platform, including suggestions for improvements and usability evaluations
* Results and expectations of the project manager, THE TEACHER IN QUESTION, who will be the one who guides through the development.

**Supporting or Background Information:**
* Technical Documentation: Information on the technologies used in NC development, such as Django for the backend and web technologies for the user interface.
* Standards and Good Practices: References to web accessibility standards (WCAG) and recommended practices for security on educational platforms.
* Project Context: Description of the current problem in the online educational market, such as the difficulty in finding qualified educators and the need for a comprehensive platform to manage reservations and payments.

**Description of the Problems to be Solved by the Software:**
* Difficulty Finding Educators: The platform addresses the lack of effective tools to search and compare educators online.
* Reservations and Payments Management: Solve the complexity of managing reservations and payments in an integrated and secure way.
* Accessibility to Educational Resources: Facilitates access to a wide range of educational resources and services in a centralized and personalized way.
* Difficulty in finding educational services easily: hence the inclusion of the chatbot with AI

**Special Packaging Instructions:**
* Packaging the Code: 
* The Django project source code must be packaged in a compressed file such as .zip or .tar.gz. This file should contain all the project files, including: Django project directories (manage.py, settings.py, etc.).
* Any static or media files needed by the application. Configuration and necessary files for using AI
* Package Contents:
* Source Code: The project code, excluding automatically generated files such as cache files.
* Dependencies: A requirements.txt file or Pipfile that lists all the Python dependencies required for the project.
* Environment Configuration: Include a README.md file with configuration instructions and a setup.py file if necessary to install dependencies or configure the environment.
* Documentation: Include technical documentation that explains how to install, configure and deploy the project.
* Security Considerations:
* Data Protection: Ensure that the platform complies with data security standards, including the protection of personal information and payment details.

# 3. Specific requirements
## 3.1 External interfaces
**Django Email Framework:**

![image](https://github.com/user-attachments/assets/243b84eb-eb83-422a-bc9b-263a143c36e5)
![image](https://github.com/user-attachments/assets/6c607cd5-90bd-491a-9227-c3c8fae957d8)

**AI Interface:**

![image](https://github.com/user-attachments/assets/a22abebb-f9fe-46a3-bb61-8b071f724afd)
![image](https://github.com/user-attachments/assets/40ac85ed-60bc-4e76-a779-3c3d4440468c)

## 3.2 Functions
1. **Login / Register**
    The system *shall* allow users to log in and register with a secure authentication process.

2. **Search with Different Filters**
    The system *shall* provide search functionality with different filters to help users find teachers or courses.

3. **Add Favorite Teacher or Category**
    The system *shall* allow users to add a teacher or category to their favorites for quick access.

4. **Rating**
    The system *shall* enable users to rate teachers and courses after they’ve completed a session.

5. **Profile and Credential Modification**
    The system *shall* allow users to modify their profile information and credentials.

6. **View Teacher or Course Data**
    The system *shall* allow users to view detailed data about teachers or courses.

7. **Class Reservation or Classes**
    The system *shall* allow users to reserve classes or book sessions with teachers.

8. **Payment System**
    The system *shall* support secure payment processing for classes and services.

9. **Student Resources System**
    The system *could* provide resources for students, such as study materials or guides.

10. **Chat with AI to Understand which Professional to Look for**
    The system *shall* include an AI chat feature to help users find the right professional based on their needs.

11. **Create Call or Meeting (Teams, Meet, Zoom, etc.)**
    The system *could* allow users to create calls or meetings using platforms like Teams, Meet, or Zoom.

12. **Chat with Professionals**
    The system *should* provide a chat feature for users to communicate directly with professionals.

13. **Notification System**
    The system *should* have a notification system to inform users of important updates or changes.

14. **Teacher Comparison System**
    The system *could* allow users to compare different teachers based on various criteria.

15. **Personal Blog for Teachers Only**
    The system *could* provide a personal blog feature for teachers to share content with students.

16. **Ranking System**
    The system *should* include a ranking system to display top-rated teachers or courses.

17. **Sale of Courses or Extra Content**
    The system *could* allow the sale of courses or additional content for users.

18. **Change Language**
    The system *could* allow users to change the language of the interface.

19. **Tests (Quiz or Exam)**
    The system *should* provide the ability to create and take quizzes or exams.

20. **Change Page Theme**
    The system *could* allow users to change the theme of the page for a personalized experience.

## 3.3 Usability requirements
**Easy navigation**, users such as professors or students should be able to navigate between multiple sections of the platform (profile management, search, scheduling, payments) with no more that 3 clicks form any given page. 
**Search function efficiency**, the search function should allow users to find relevant educators within 5 seconds after entering search criteria. The system consistency should return  search results within this timeframe, even under peak load conditions of the system.
**Mobile responsiveness**, the platform should be fully functional and provide optimal user experience on mobile devices with its screen size ranging normally from 10cm to 25cm long.
**Search result relevance**, NC platform should return relevant educator profiles in response to user queries. Ensuring that 90% of users find the top 3 results to be relevant to their search.
**Newbie or inicial experience**, new users to the platform should be able to complete the inicial process (that includes profile creation, initial search, and booking) within 5 minutes.

## 3.4 Performance requirements
**Static Numerical Requirements:**
* NexClass should support up to 10,000 simultaneous users during peak periods of operations, load testing should verify that the system can handle 10,000 concurrent users without significant degradation in performance, such as slow response times or system outages.
* The platform must be capable of handling up to 500gb of user data, including profiles, transaction records, and feedback data. Data storage and retrieval operations should be tested to ensure they can efficiently manage up to 500gb of data while maintaining fast access times.
**Dynamic Numerical Requirements:**
* Amount of Data Processed Within Certain Time Periods, During peak workload conditions, NCshould be able to handle up to 10 GB of data traffic per hour, including streaming content, file uploads, and downloads.
* The system must maintain an average response time of less than 5 seconds for user requests (e.g., loading pages, submitting forms) under normal conditions, and less than 10 seconds under peak load conditions.
* Changes made by users (e.g., scheduling updates, profile edits) should be synchronized across all relevant system components within 1 minute , ensuring real-time data consistency.

## 3.5 Logical database requirements

**Types of Information Used by Various Functions:**

* User Management: Information about users, including their names, email addresses, passwords, registration dates, and profile pictures. This is managed in the usuario table.
* Class Management: Information regarding classes such as title, description, category, date, duration, cost, and modality, managed in the clase table.
* Reservation System: Information about reservations, including the class reserved, student involved, reservation date, and status. This data is in the reserva table.
* Payment Processing: Information on payments including the amount, payment method, and date. This data is stored in the pago table.
* Professor Management: Information about professors, such as their specialties, biography, rating, availability, and pricing. This data is managed in the profesor table.
* Student Management: Information about students, their user profiles, and favorite classes or professors, found in the estudiante table.
* Review System: Information on reviews including ratings, comments, and the date of the review. This is managed in the reseña table.
* Resource Management: Information about resources associated with classes, such as titles, descriptions, types, costs, and URLs, found in the recurso table.

**Frequency of Use:**

* User Management: Accessed frequently during user registration, login, and profile updates.
* Class Management: Regularly accessed by students searching for and booking classes, and by professors managing their offerings.
* Reservation System: Accessed whenever a student makes or views a reservation.
* Payment Processing: Accessed during the payment process and for financial record-keeping.
* Professor Management: Accessed when students search for professors or when professors update their profiles.
* Student Management: Accessed when students log in, update their profiles, or search for favorite classes/professors.
* Review System: Accessed whenever a student posts a review or other students view them.
* Resource Management: Accessed when resources are uploaded or viewed by students.

**Accessing Capabilities:**

* Admin Users: Full access to all tables for management and monitoring.
* Students: Access to usuario, estudiante, clase, reserva, pago, reseña, and recurso tables for actions like viewing, booking, paying, and reviewing classes.
* Professors: Access to usuario, profesor, clase, reseña, and recurso tables for actions like managing their profile, classes, and resources.
* System Components: Automated access to all tables for processes such as payment processing, sending notifications, and generating reports.

**Data Entities and Their Relationships:**

* Entities: The primary entities include usuario, profesor, estudiante, clase, reserva, pago, reseña, and recurso.
* Relationships:
* Each usuario can be linked to a profesor or estudiante.
* Each profesor offers multiple clase.
* Each estudiante can reserve multiple clase through reserva.
* Each reserva has an associated pago.
* Each clase can have multiple reseña.
* Each clase can be linked to multiple recurso.

**Integrity Constraints:**

* Primary Key Constraints: Each table has a primary key (UsuarioID, ProfesorID, EstudianteID, ClaseID, ReservaID, PagoID, ReseñaID, RecursoID) ensuring the uniqueness of records.
* Foreign Key Constraints:
* EstudianteID in reseña, reserva, and pago tables.
* ProfesorID in the clase table.
* ClaseID in reserva, reseña, and recurso tables.
* ReservaID in pago.
* Not Null Constraints: Fields such as Nombre, Correo, Contraseña, Titulo, Fecha are mandatory.
* Unique Constraints: Fields like Correo must be unique to prevent duplicate user registrations.
* Referential Integrity: Ensuring that references between tables are consistent and that no orphan records exist.

**Data Retention Requirements:**

* User Data: Retained indefinitely, with the option for users to request account deletion, which anonymizes personal data but retains transactional records for auditing.
* Class and Reservation Data: Retained indefinitely for historical reference, reporting, and compliance purposes.
* Payment Records: Retained for a minimum of 5 years to comply with financial regulations.
* Reviews: Retained indefinitely as long as the associated class or professor profile exists.
* Resources: Retained as long as the associated class is active or relevant. Can be archived or deleted as needed.

## 3.6 Desing constraints
**Compatibility with Legacy Systems**

* Description: NexClass should be compatible with existing learning management systems (LMS) that may be in use by educational institutions or individual users. This includes the ability to integrate data from these systems through standard formats, such as SCORM, and APIs that enable interoperability. 
* Impact: Database design and application architecture must consider this compatibility, which may require implementing adapters or using middleware to facilitate integration.

**Compliance with Data Protection Regulations (GDPR)**

* NexClass must comply with the General Data Protection Regulation (GDPR) of the European Union, guaranteeing the protection of users' personal data, especially regarding obtaining consent, the possibility of access, modification and deletion of data , and safety in its handling.

**Performance and Scalability**

* NexClass must be able to handle a high volume of concurrent users, especially during peak hours, without compromising performance. This includes the need to optimize database queries, implement caching strategies, and use load balancing techniques.
* Impact: The architecture should be designed to be highly scalable and capable of handling the expected user traffic, using monitoring and optimization tools to maintain optimal performance.

**Use of Specific Technologies (Django)**

* Description: The platform must be developed using the Django framework for the backend, in conjunction with a frontend based on compatible technologies. This decision imposes limitations on how functionality and data handling can be structured within the application.
* Impact: Design options are restricted to what the Django framework allows, which affects the structure of the project, the choice of libraries, and how additional services are integrated.

**Payment Management**
 
* Description: NexClass must integrate a secure and reliable payment solution that allows users to carry out transactions within the platform. This integration must comply with financial security regulations, such as PCI DSS, and support multiple payment methods (credit cards, debit cards, etc.). 
* Impact: System design should include additional encryption mechanisms and security measures to protect users' financial information. Additionally, the architecture must be compatible with the APIs of the chosen payment providers, which could limit implementation options and require additional security testing.

**Accessibility**

* Description: NexClass must comply with web accessibility standards
* Impact: User interface design and technology selection should align with accessibility best practices, which may include support for screen readers, closed captioning, and other aids.

# 4 Video
https://youtu.be/DmrfSTd_hI4

# 5 Project management
https://github.com/jpjimenezq/NexClass

