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

# Key use-cases
### create task
* Function: add a new task to the database 
* Description: users add a new task to the database via useMutation hook provided by @apollo-client, the data is then converted into JSON format and stored in MongoDB database.
* Inputs: The user uses a form to input new information of the new task. The system calls the function when the user submits the forms. the variables for the function would be all the fields of the forms
* Source: database from MongoDB
* Outputs: the useMutation hook returns an object that represent the current state of the mutation's execution, which indicates whether the mutate has been called or is currently loading.
### update a specific task
* Function: update a single existing entity in the database
* Description: users update specific data via useMutation hook.
* Inputs: The user uses a form to update new information of the existing task. The system calls the function when the user submits the forms. the variables for the function would be all the fields of the forms along with the id of the task
* Source: database from MongoDB
* Outputs: the useMutation hook returns the id of the modified entity, along with the values of the fields that are changed.
### delete a task
* Function: delete a single existing entity in the database
* Description: users delete specific data via useMutation hook.
* Inputs: The user clicks on the bin-icon button to delete the task. The system then sends the user a popup message that they agree with deleting the task. Then the system calls the function to remove the task after the user clicks "agree".
* Source: database from MongoDB
* Outputs: the useMutation hook returns the id of the deleted entity

***
# Sequence Diagram
![Sequence Diagram](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/new%20sequenceDiagram.drawio.png)

***
# Architecture
## MVC design pattern
![Architecture diagram](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/architecture.drawio.png)
### Model (Mongoose)
Mongoose's model define the database part. This is where we store all the data for our application. It uses apollo-server-express to communicate with the MongoDB database.
### Controller (ExpressJS and Node.JS)
Express and NodeJs do all the functional programming and are considered as a bridge of data communication for the Client side and the Database. Since our app has Voice-Interface support, Speechly allows users to add/update data to our application via speaking along with standard input form. It uses @apollo/client to communicate with the back-end service(mongoose).
### View (ReactJs)
The Client-side will be written in JavaScript, HTML, and CSS using ReactJS. The user interact with this layer to access all the features of our application.
## frameworks and libraries (updated)
![Frameworks and Libraries](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/architecture(UPDATED).png)

***
# UML Class diagram(s)
![UML Class Diagram](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/classDiagram(UPDATED).png)

***
# Database
### MongoDB data collections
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




