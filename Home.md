# Welcome to the PassDatClass wiki!

## The final version of our project is available here: [PassDatClass.zip] (https://drive.google.com/file/d/1HGvRps_G2Wyf9CmEp_qsXAjXpurQgltY/view?usp=sharing)

### Meeting Times are Sundays from 3:00 pm to 5:00 pm in Strozier Library.

### User Stories:

1. As a student (end user), I want to pick my grades up from a very low GPA (1.6) so that I am able to graduate, get a good job and achieve success as I define it.
2. As a tutor (end user), I want to advertise my successful tutoring methods and services so that I can provide academic assistance to struggling students while also getting paid.
3. As a grad student (end user), I want to market my tutoring services for others to use.
4. As an undergrad (end user), I want a really easy way to find and contact tutors at my school through email, text, or a phone call. 
5. As a tutor (end user), I want to my contact information to be secured so I am the only user able to edit my personal information.
6. As a user (end user), I want the app to be user-friendly so I am able to navigate the app easily without having to learn it.


### Class Diagram:
![alt text](https://github.com/zapzip2013/PassDatClass/raw/master/Main2.jpg)
1. The user is just a future feature not implemented but already thought about local capabilities
2. Tutor handles all the information related with him in order to be stored by an instance of Course and contains the methods to request a change and finally edit it if it's allowed.
3. Course acts as a container of the properties of a course and all the tutors related.
4. Search accepts several terms and it will generate the query to finally generate one course corresponding to that.
5. Sorted contains the criteria for sorting
6. SQL Interact acts as "middle layer", so all the classes when they want to interact with the DB they will give the SQL sentence to this class and then this class will return the result of the query. This class will not process the outputs.

### Sprint Backlog
Our backlog can be found on our real-time Google Sheet at https://docs.google.com/spreadsheets/d/1xJIgh8_jW7Uk2SnDxheHH9KZo9QVmF8Y23Vtf3s8XU0/edit?usp=sharing

### Roadmap
![](https://i.imgur.com/RMkAqpH.png)

### Group Pairings (Current)
1. Jordan Mussman & Tyree Lewis
2. Alex Holmstock & Jose Torres
3. Daniel Gibney & Bradley Close