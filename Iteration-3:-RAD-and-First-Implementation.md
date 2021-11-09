# Self Productivity App(MERN stack)
# Team Members
* [Thi Kieu Vi Nguyen](https://github.com/ViNguyen3747)
* [Phuoc Bao Long Le](https://github.com/longle38)
* [Ombeni Nusra](https://github.com/onusra)

***
# Requirements Analysis Document (RAD)
## 1. Introduction
### i. Purpose of the system
* In our society nowadays, people are expected to work long hours and pass on vacation days. People believe that they must always be productive to be successful. This means that they will not take care of themselves. But by taking some time out to engage in self-care, you may relieve some pressures everyday after a long day at work. We create a Self-Productivity App to allow people or users to set their goals, track time spent on each activity daily and weekly to see how much time they spend on each self-care aspect.

### ii. Scope of the system
* This web application bring awareness for people who are struggling with managing their time
* This app retrieves data from the database base on user’s token when they sign into the application  
### iii. Objectives and success criteria of the project
* Success criteria #1: System correctly retrieves data of different users via their json web token
* Success criteria #2: The system successfully pulls data from the mongDB, and correctly updates the data into the database.
* Success criteria #3: When users do not sign in, the system will automatically display mock data from mongoDB.
### iv. Definitions, acronyms, and abbreviations
* MERN: The MERN stack stands for MongoDB, Express.js, React.js, and Node.js.
* MongoDB: open-source database
* Express: A web application framework for Node.js
* React: A client-side JavaScript framework
* Node.js: JavaScript run-time environment that executes JavaScript code outside of a browser
* Apollo Client: is a comprehensive state management library for JavaScript that helps you to manage local and remote data with GraphQL. We can use it to fetch, cache, and modify data and it automatically updates the user interface.
* Apollo Server: is an open-source, spec-compliant GraphQL server.
* GraphQL: is a query language for application programming interface (APIs) and a runtime for fulfilling those queries with your existing data.
### v. References
#### Definition of MERN, MongoDB, Express, React, Node.js
* What is The mern stack? introduction & examples. MongoDB. (n.d.). Retrieved November 8, 2021, from
 (https://www.mongodb.com/mern-stack)
#### Definition of Apollo client
* Introduction to Apollo client. Apollo GraphQL Docs. (n.d.). Retrieved November 8, 2021, from
 (https://www.apollographql.com/docs/react/)
#### Definition of Apollo Server
* Introduction to Apollo Server. Apollo GraphQL Docs. (n.d.). Retrieved November 8, 2021, from
 (https://www.apollographql.com/docs/apollo-server/)
#### Definition of GraphQL
* GraphQL. (n.d.). Retrieved November 8, 2021, from
 (https://graphql.org/)
### vi. Overview
* Nowadays, people are struggling with managing and balancing their daily or weekly works and routines, and that leads to the lack of self-care. With our Self-Productivity application, it will help users to balance their lives by setting up users’ goals, tracking their time spent daily and weekly. Each activity is sorted by name, category, amount of time needed, and level of priority. Significantly, the app allows users to input by either speaking or typing in. It will have an AI voice generator to extract the activity’s name, category, level of priority, and time. Our web application will drastically help people to balance their life and improve their self-care.
## 2. Current system
* Nowadays, there are multiple applications designed like a to-do list that help people keep track of their works, hobbies, self-care, etc. But with our Self-Productivity App, we will use a voice interface from Speechly that users can speak into the app and it will automatically sort users’ activities.
## 3. Proposed system
### i. Overview
* The Web Application will allow users to keep track of their self-care activities in terms of the amount of time they spend on each self-care aspect weekly and daily. 
### ii. Functional requirements
* The system will allow users to sign in, query and mutate their data. Then all the changes will be sent back to the MongoDB database
* The system will allow users to set a timer for each activity.
* The system will allow voice interface for inputting/updating data along with standard forms.
* The system will calculate the percentage of time spent on each category and display the report for the day (pie chart) and for the last 10 days (column chart).
### iii. Non functional requirements 
#### a. Usability
#### b. Reliability
#### c. Performance
#### d. Supportability
#### e. Implementation
#### f. Interface
* User Guide
![User Guide Diagram](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/a26e3cbd17ce0ecfa11f9e68ae20a5b3bc68bf04/images/User%20Interface/User%20Guide.png)
* Calendar
![Calendar Diagram](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/a26e3cbd17ce0ecfa11f9e68ae20a5b3bc68bf04/images/User%20Interface/calendar.png)
* Form
![Form Diagram](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/a26e3cbd17ce0ecfa11f9e68ae20a5b3bc68bf04/images/User%20Interface/form.png)
* TaskCards
![TaskCards Diagram](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/a26e3cbd17ce0ecfa11f9e68ae20a5b3bc68bf04/images/User%20Interface/taskcards.png)

#### g. Packaging
#### h. Legal

### iv. System models
#### a. Scenarios
#### b. Use case model
![Use Case Diagram](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/updated%20use%20case.png)
#### c. Object model
![UML Class Diagram](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/classDiagram(UPDATED).png)
#### d. Dynamic model
![Dynamic Model](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/dynamic%20model.png)
#### e. User interface-navigational paths and screen mock-ups
![User Interface Path](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/User%20Interface/user%20inteface%20path.png)
## 4. Glossary
* MongoDB NoSQL database, GraphQL Query and Mutation, MERN   
***





