# Self Productivity App(MERN stack)
# Team Members
* [Thi Kieu Vi Nguyen](https://github.com/ViNguyen3747)
* [Phuoc Bao Long Le](https://github.com/longle38)
* [Ombeni Nusra](https://github.com/onusra)

***
# System Design Document (SDD)
## 1. **Introduction**
### i. Purpose of the system
* In our society nowadays, people are expected to work long hours and pass on vacation days. People believe that they must always be productive to be successful. This means that they will not take care of themselves. But by taking some time out to engage in self-care, you may relieve some pressures every day after a long day at work. We create a Self-Productivity App to allow people or users to set their goals, track time spent on each activity daily and weekly to see how much time they spend on each self-care aspect.

### ii. Design goals
* This web application brings awareness for people who are struggling with managing their time
* This app retrieves data from the database based on user's tokens when they sign into the application  

### iii. Definitions, acronyms, and abbreviations
* MERN: the MERN stack stands for MongoDB, Express.js, React.js, and Node.js.
* MongoDB: an open-source database
* Express: a web application framework for Node.js
* React: a client-side JavaScript framework
* Node.js: a JavaScript runtime environment that executes JavaScript code outside of a browser
* Apollo Client: a comprehensive state management library for JavaScript that helps you manage local and remote data with GraphQL. We can use it to fetch, cache, and modify data, and it automatically updates the user interface.
* Apollo Server: an open-source, spec-compliant GraphQL server.
* GraphQL: a query language for application programming interface (APIs) and a runtime for fulfilling those queries with your existing data.
* jsonwebtoken: a compact URL_safe means of representing claims to be transferred between two parties
* jwt-decode: helps to decode JWTs token which is Base64Url encoded.
* Gulp: is used for packaging the app. It is a build tool that automates many repetitive tasks of modern web development, including running a local server, minifying code, optimizing images, preprocessing CSS.
### iv. References
#### Definition of MERN, MongoDB, Express, React, Node.js
* What is The mern stack? introduction & examples. MongoDB. (n.d.). Retrieved November 8, 2021, from
 (https://www.mongodb.com/mern-stack)
#### Gulp
* Gulp.js. gulp. (n.d.). Retrieved November 9, 2021, from https://gulpjs.com/. 
#### Definition of Apollo client
* Introduction to Apollo client. Apollo GraphQL Docs. (n.d.). Retrieved November 8, 2021, from
 (https://www.apollographql.com/docs/react/)
#### Definition of Apollo Server
* Introduction to Apollo Server. Apollo GraphQL Docs. (n.d.). Retrieved November 8, 2021, from
 (https://www.apollographql.com/docs/apollo-server/)
#### Definition of GraphQL
* GraphQL. (n.d.). Retrieved November 8, 2021, from
 (https://graphql.org/)
#### Definition of JWT (JSonWebToken)
* auth0.com. (n.d.). Jwt.io. JSON Web Tokens. Retrieved November 9, 2021, from https://jwt.io/. 
#### Definition of jwt-decode
* JWT-decode. npm. (n.d.). Retrieved November 9, 2021, from https://www.npmjs.com/package/jwt-decode. 
### v. Overview
* Nowadays, people are struggling with managing and balancing their daily or weekly works and routines, leading to a lack of self-care. Our Self-Productivity application will help users balance their lives by setting up users' goals and tracking their time spent daily and weekly. Each activity is sorted by name, category, amount of time needed, and level of priority. Significantly, the app allows users to input by either speaking or typing in. It will have an AI voice generator to extract the activity's name, category, level of priority, and time. Our web application will drastically help people to balance their life and improve their self-care.
## 2. **Current software architecture**
* Nowadays, multiple applications are designed like a to-do list that helps people keep track of their works, hobbies, self-care, etc. But with our Self-Productivity App, we will use a voice interface from Speechly that users can speak into the app and automatically sort users' activities.
## 3. Proposed software architecture
### i. Overview
* The Web Application will allow users to keep track of their self-care activities in terms of the amount of time they spend on each self-care aspect weekly and daily. 
### ii. Subsystem decomposition

### iii. Hardware/software mapping

### iv. Persistent data management

### v. Access control and security

### vi. Global software control

### vii. Boundary conditions

## 4. Subsystem services


***