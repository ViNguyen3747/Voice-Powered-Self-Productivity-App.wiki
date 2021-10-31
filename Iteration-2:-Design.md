# Self Productivity App(MERN stack)
# Team Members
* [Thi Kieu Vi Nguyen](https://github.com/ViNguyen3747)
* [Phuoc Bao Long Le](https://github.com/longle38)
* [Ombeni Nusra](https://github.com/onusra)
# Vision Statement
A software that allows users to set goals and track the amount of time they spend on each activity set. The app allows users to monitor how much time they spend on work, study, selfcare, hobbies and many others. Users activities are sorted by name, category, amount of time needed and level of priority. Users can input data using voice command or typing.

***
# Feature List
* A user shall be able to input data or about their preferred activities using voice command or typing.
* A user shall be able to update his/her information already stored by the app.
* A user shall be able to delete information stored by the app.
* The app will track the time spent on activities and show how it is distributed among user's activities and hobbies.
***
# UML Use Case Diagram
![Use Case Diagram](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/updated%20use%20case.png)

***
# use-cases
* Users will log in to their account using Google Login and JWT (JSON web token)Token-Based Authentication.
* Data is retrieved by users typing or speaking into the web app, then an AI voice generator will extract activity's name, category, level of priority, and time, then the web app will run through analysis of users activities and determine if users are in a good habit or not by displaying graphics/charts based on categories, then the app can notify or warn users about their unbalanced life or congratulate them on keeping a healthy lifestyle by displaying a message.
* Users can set a time tracker for each of the tasks that they input, so this app will base on the time spent for each activity to generate the report.
# Key use-cases
### create task
Function: add a new task to the database 
Description: users add a new task to the database via useMutation hook provided by @apollo-client, the data is then converted into JSON format and stored in MongoDB database.
Inputs: The user uses a form to input new information of the new task. The system calls the function when the user submits the forms. the variables for the function would be all the fields of the forms
Source: database from MongoDB
Outputs: the useMutation hook returns an object that represent the current state of the mutation's execution, which indicates whether the mutate has been called or is currently loading.
### update a specific task
Function: update a single existing entity in the database
Description: users update specific data via useMutation hook.
Inputs: The user uses a form to update new information of the existing task. The system calls the function when the user submits the forms. the variables for the function would be all the fields of the forms along with the id of the task
Source: database from MongoDB
Outputs: the useMutation hook returns the id of the modified entity, along with the values of the fields that are changed.
***
# UI Sketches ([Figma files](https://www.figma.com/file/hlIdzKbSGlB6K128OXEAS4/self-productivity?node-id=0%3A1))
![Today](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/today.png)
![Upcoming](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/upcoming.png)
![Report](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/report.png)

***
# Sequence Diagram
![Sequence Diagram](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/new%20sequenceDiagram.drawio.png)
***
# Architecture
![Architecture diagram](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/architecture.drawio.png)

***
# UML Class diagram(s)
![UML Class Diagram](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/classDiagram(UPDATED).png)

***
# Database
### MongoDB
![mongodb database](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/mongodb.png)

### Graphql data model
![graphql data model](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/graphql.png)

***
# Initial Code
two main folders Client and Server are created. All the needed packages are installed for both client and server sides.

### initializing the server
https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/server/app.js

### adding MongoDB support
* Defining DB Schemas: https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/tree/master/server/Database/Models
* Configuring MongoDB Connection: https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/tree/master/server/Database/util

### adding Apollo GraphQL configuration
* Defining the GraphQl schema (types, queries, and mutations): https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/tree/master/server/typeDefs
* Defining the GraphQl resolvers (how to populate data for every field in the schema so that it can respond to requests for that data): https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/tree/master/server/Resolvers




