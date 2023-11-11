# UML Statemachine Diagrams
For each microservice, describe the stateful behaviour with a UML Statemachine. Make sure that the Statemachines are able to communicate with appropriate events (or messages) that are also consistent with your Sequence Diagrams (update if need be) and Activity Diagrams (see below). On your Wiki, create a section "State Models" where you include the Statemachine Diagrams. Please add a textual explanation (not just the diagrams).

## User Management State Diagram
![State Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/User_Managment_SD.drawio.png?raw=true)

[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FUser_Managment_SD.drawio.png)
### Description

- Initial State: Starting state of the system site. This page includes options for logging in, viewing ED information, and completing the virtual triage. 

- User Access: This state refers to the page where a user can either choose to login or register their account. The two interfaces offered at this page are createUser for registration and authenticateUser for login.

- Log-In State: This state involves the authenticateUser interface responsible for verifying the user’s login credentials. It does this by comparing the inputted credentials with the data stored in the user database. The system then transitions from the “Logging In” state to the “Logged In” state, and the user can access the system’s features based on their user permissions.

- Registering Account State: The system transitions to this state when a user inputs their information to create a new account using the createUser interface.

- Getting User State: The system transitions to this state when the user’s information is retrieved from the database using the getUser interface. This interface is called by the other microservices to fetch user information for a logged in user.

- Updating User State: The system transitions to this state when a user updates their information in the database using the updateUser interface. This state is connected to the logged in state since a user must be logged in to update information saved to their account.

- Final State: The system transitions to this state following the getUser call that either returns to the previous microservice with the user’s information or a message stating the provided user is invalid.


## ED Services State Diagram
![State Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/ED_Services_SD.drawio.png?raw=true)

[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FED_Services_SD.drawio.png)

### Description

## Appointment Booking State Diagram
![State Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/appointment_booking.drawio.png?raw=true)

[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2Fappointment_booking.drawio.png)
### Description


