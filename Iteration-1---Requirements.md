# Self Productivity App(MERN stack)
# Team Members
* Thi Kieu Vi Nguyen
* Phuoc Bao Long Le
* Ombeni Nusra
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
![Use Case Diagram](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/useCase%20(1).png)
***
# UI Sketches [Figma files](https://www.figma.com/file/hlIdzKbSGlB6K128OXEAS4/self-productivity?node-id=0%3A1)
![Today](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/today.png)
![Upcoming](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/upcoming.png)
![Report](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/report.png)

***
# Key use-cases
* Users will log in to their account using Google Login and JWT (JSON web token)Token-Based Authentication.
* Data is retrieved by users typing or speaking into the web app, then an AI voice generator will extract activity's name, category, level of priority, and time, then the web app will run through analysis of users activities and determine if users are in a good habit or not by displaying graphics/charts based on level of priority, then the app can notify or warn users about their unbalanced life or congratulate them on keeping healthy lifestyle by displaying a message.
* Users can set timer for each of their tasks that they input, so this app will notify users when they need to stop their current activity and start a new one.
***
# Architecture
![](https://github.com/ViNguyen3747/Voice-Powered-Self-Productivity-App/blob/master/images/pic1.png)
***
### Server
### Client