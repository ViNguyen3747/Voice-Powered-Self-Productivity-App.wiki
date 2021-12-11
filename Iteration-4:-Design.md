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
* Our interface is colorful, very easy to use and understand, we hope that Self Productivity web app will be easy to reach to every range of ages of users.
* Our web page should load fast
* The push to talk button of the web page should react and input the user's component immediately after they use the button.
* A user shall be able to input their information and component by typing in to the web application 
* A user should be able to receive notification about their performance weekly and daily 
* A user should be able to login or register  to their own account and save their goals 
* The web application should analyze the user's data that they input each day or week and display it on a chart in the Report page.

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
* Currently, we have built the frontend for our Self Productivity web application. All the links to User Guide, Sign In, Sign Up, Today, Upcoming, and Report have worked. All the pages are already fully functional. Users can start to sign up, sign in and input data into the web app. Finally, in our frontend we need to finish the Report page, add voice interface of Speechly. In our server we need to add Google Authentication. 

## 3. Proposed software architecture
### i. Overview
* The Web Application will allow users to keep track of their self-care activities in terms of the amount of time they spend on each self-care aspect weekly and daily. 
### ii. Subsystem decomposition
![Subsystem Decomposition](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/hardware/subsystem.png)
### iii. Hardware/software mapping
![Hardware Software mapping](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/hardware/hardwaresoftware%20mapping.png)
### iv. Persistent data management
![Data Management](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/final/update%20Data%20management.drawio.png)
* Task Model Configuration: https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/server/src/Database/Models/Task.js
* User Model Configuration: https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/server/src/Database/Models/User.js
### v. Access control and security
* Access Control: 
* > Admin users can have access to users collection and tasks collections and mutate data on MongoDB
* > Regulars Users when logging in can only have access to Task Collection owned by them. Without being authorized, users can only see mock data and will not be able to make changes to the mock data.
* Security:
> System implements hashing password algorithm and Json Web Token for user authentication

### vi. Global software control
* When users register to the web, the server will create an ID for the users. When they login the page, the database will be changed based on the user's ID. 
* The Task collection of MongoDB has a field named “owner” which holds the owner ID. In the Apollo server configuration of the server side, we implemented a context which uses authentication middleware to verify the user's ID. Whenever users make change on the database, it will be reflected synchronously in MongoDB 

### vii. Boundary conditions
* Authentication: On the server side, we use the YUP package to validate registration/signup form form. When the user fails to meet the validation of each form, the system will notify the user. When users use email and password to sign in to the system, the server will decode the user token and compare it on the server side with a user token that they got from the database. If the token does not match, the system will notify them and the user cannot login. 

* Task form: When the user has not signed in to  the system, the system will notify them to sign in whenever the user tries to add a new task. When the user adds a new Task, if they missed any field in the Task form, the system will notify them and does not allow them to add any field until they fill all the fields in the Task form.
## 4. Subsystem services
![Subsystem Services](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/hardware/updated%20subsystem%20service.png)
### Glossary
* MERN: MongoDB, ExpressJS, React, NodeJS
* Apollo: a framework for storing and fetching data
* GraphQL: an API query language
* GraphQL Query: retrieving data
* GrahQL Mutation: Updating data
## 5. Appendix. Project Plan
![timeline](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/hardware/timeline.png)
## 6. Reference
[SDD explanation](https://www.cs.fsu.edu/~lacher/courses/COP3331/sdd.html)
***