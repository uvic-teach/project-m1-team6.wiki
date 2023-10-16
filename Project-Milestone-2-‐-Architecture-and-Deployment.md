## Design - Component & Connector View
- UML Component Diagram and textual description of design explaining each microservice

![Component Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/Component_Diagram.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FComponent_Diagram.drawio.png)

Description:

This system is composed of a main website interface and three microservices. The microservices include User Management, ED Services, and Appointment Booking.

### User Management

User management consists of a user database that stores user data and is responsible for user login, user registration.

Provided interfaces for users: `createUser`, `updateUser`, and `authenticateUser`
* `createUser` is used for user registration and allows the user to input information for the fields stored in the user database
* `updateUser` allows the user to modify their account information
* `authenticateUser` verifies if a user is valid by checking their log-in credentials in the user database

Provided interface for microservices: `getUser`
* `getUser` provides user information required by ED Services and Appointment Booking microservices.  

User fields stored in the data table: `USER_ID` (Primary Key), `USERNAME`, `FIRST_NAME`, `LAST_NAME`, `PASSWORD` (hashed), `EMAIL_ADDRESS`, and `LOCATION`


### ED Services
ED Services consists of a ED database that stores information on ED locations, capacities, and wait times.

Provided interfaces for users: `setLocation`, 
* `setLocation` allows users to input their preferred location. Location can be inputted manually by the user or be grabbed from User Management using `getUser` if the user is logged in to their account

Provided interfaces for microservices: `getED`
* `getED` provides information on the selected ED that is used by the Appointment Booking microservice




### Sequence Diagrams
Sequence Diagrams for each Scenario (each use case) and textual description
***
Use Case #1: A patient visits ED through in person triage

***
Use Case #2: CTAS3 Patient uses Virtual Triage

***
Use Case #3: Patient takes over the counter medication

***
Use Case #4: Patient contacts nurse/clinician

***
Use Case #5: Patient visits ED after waiting at home

***
Use Case #6: CTAS2 Patient uses Virtual Triage

***

## Allocation View
- UML Deployment Diagram and textual description of chosen deployment technologies (per microservice). Describe and point out evidence that you have successfully deployment skeleton microservice stubs.
- Team responsibility table showing which team members work on which microservice component

## Interface specifications
- Documentation for each interface or links to external site like Postman or Swaggerhub

## Contribution summary
- Explain which team member contributed what to this milestone