# Self Productivity App(MERN stack)
# Team Members
* [Thi Kieu Vi Nguyen](https://github.com/ViNguyen3747)
* [Phuoc Bao Long Le](https://github.com/longle38)
* [Ombeni Nusra](https://github.com/onusra)

***
# Requirements Analysis Document (RAD)
## 1. Introduction
### i. Purpose of the system
* In our society nowadays, people are expected to work long hours and pass on vacation days. People believe that they must always be productive to be successful. This means that they will not take care of themselves. But by taking some time out to engage in self-care, you may relieve some pressures every day after a long day at work. We create a Self-Productivity App to allow people or users to set their goals, track time spent on each activity daily and weekly to see how much time they spend on each self-care aspect.

### ii. Scope of the system
* This web application brings awareness for people who are struggling with managing their time
* This app retrieves data from the database based on user's tokens when they sign into the application  
### iii. Objectives and success criteria of the project
* Success criteria #1: Users correctly retrieve their data via their JSON web token
* Success criteria #2: Users successfully make changes on data and see the correct updated data in the user interface.
* Success criteria #3: Users cannot make changes on mock data because they haven't signed in/up.
* Success criteria #4: Users will be able to manage their time, they can be more productive.
* Success criteria #5: Users will be able to use voice commands to add/update tasks, switch between routes (pages).  
### iv. Definitions, acronyms, and abbreviations
* Express: a web application framework for Node.js
* React: a client-side JavaScript framework
* Node.js: a JavaScript runtime environment that executes JavaScript code outside of a browser
* Apollo Client: a comprehensive state management library for JavaScript that helps you manage local and remote data with GraphQL. We can use it to fetch, cache, and modify data, and it automatically updates the user interface.
* Apollo Server: an open-source, spec-compliant GraphQL server.
* GraphQL: a query language for application programming interface (APIs) and a runtime for fulfilling those queries with your existing data.
* jsonwebtoken: a compact URL_safe means of representing claims to be transferred between two parties
* jwt-decode: helps to decode JWTs token which is Base64Url encoded.
* Gulp: is used for packaging the app. It is a build tool that automates many repetitive tasks of modern web development, including running a local server, minifying code, optimizing images, preprocessing CSS.
### v. References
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
### vi. Overview
* Nowadays, people are struggling with managing and balancing their daily or weekly works and routines, leading to a lack of self-care. Our Self-Productivity application will help users balance their lives by setting up users' goals and tracking their time spent daily and weekly. Each activity is sorted by name, category, amount of time needed, and level of priority. Significantly, the app allows users to input by either speaking or typing in. It will have an AI voice generator to extract the activity's name, category, level of priority, and time. Our web application will drastically help people to balance their life and improve their self-care.
## 2. Current system
* Nowadays, multiple applications are designed like a to-do list that helps people keep track of their works, hobbies, self-care, etc. But with our Self-Productivity App, we will use a voice interface from Speechly that users can speak into the app and automatically sort users' activities.
## 3. Proposed system
### i. Overview
* The Web Application will allow users to keep track of their self-care activities in terms of the amount of time they spend on each self-care aspect weekly and daily. 
### ii. Functional requirements
* The system will allow users to sign in, query, and mutate their data. Then all the changes will be sent back to the MongoDB database
* The system will allow a voice interface for inputting/updating data along with standard forms.
* The system will calculate the percentage of time spent on each category and display the report for the day (pie chart) and the last 7 days (column chart).
* The system will allow voice interface to route between pages.
### iii. Non-functional requirements 
#### a. Usability
* This application is designed for everyone. There will be a user guide page in the web app to guide the user on identifying the task categories and interacting with the application through a voice interface.
#### b. Reliability
* The app will have a "contact us" section that allows users to send messages to the app creators by filling out the form.
#### c. Performance
* MERN stacks can ensure a smooth user experience by creating a frame and displaying it instantly. The app's performance can be tested by the Lighthouse tool. The application uses Gulp to minify code, optimize images, preprocess CSS during the build process.
* The response time when deploy the app will be fast around 3 seconds.
* The response time when user input data by typing or using voice command will be fast around 3 seconds.
#### d. Supportability
* Apollo offers a built-in local state that allows the system to store the local data inside the memory cache and the remote data. When the app first loads (runs online), the retrieved data is stored in the apollo cache. In case of bad networks/losses of internet connectivity, users would interact with data they previously fetched from the server. If the users perform an offline mutation, the system will use the update callback of useMutation to call cache.modify when it is back online.
#### e. Implementation
* The app will be deployed as a react web application. Both the server and client sides will be hosted on Heroku.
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
The client and server sides will be packaged using Gulp. With Gulp, we can
* Clean the directory if it exists
* Create a directory if not exist to put all the production build
* Build React code with react-scripts
* Place the react code into the production directory
* Build the server code with the web pack
* Place the server code into the production directory
* Finally, zip all the codes.

#### h. Legal
All users' information, including first name, last name, email, will be stored on MongoDB Database. There will be no illegal actions relating to users' data.
### iv. System models
#### a. Scenarios
A user signs up to the system using Google Authentication. The server receives the request and creates a token for the user using JSON web token package. Later on, when the user signs in with the same Google account, the front-end side receives the token from the back end then decodes the user's token using jwt-decode. After signing in successfully, the user can add tasks and update or delete tasks via typing or speaking to the system. They can also go to the Report page to check the percentages of time they spent on every category for today and the last 10 days. After checking the finishing status of all the tasks in the Today section, the system will send users a pop-up message to congratulate them.
#### b. Use case model
![Use Case Diagram](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/final/update%20user%20case.jpg)
#### c. Object model
![UML Class Diagram](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/final/class%20diagram.jpeg)
#### d. Dynamic model
![Dynamic Model](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/dynamic%20model.png)
#### e. User interface-navigational paths and screen mock-ups
![User Interface Path](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/User%20Interface/user%20inteface%20path.png)
## 4. Glossary
* MERN: MongoDB, ExpressJS, React, NodeJS
* Apollo: a framework for storing and fetching data
* GraphQL: an API query language
* GraphQL Query: retrieving data
* GrahQL Mutation: Updating data

***