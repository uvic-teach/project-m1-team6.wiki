# User Management State Diagram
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


# ED Services State Diagram
![State Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/ED_Services_SD.drawio.png?raw=true)

[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FED_Services_SD.drawio.png)

### Description
- Initial state: Starting point of the ED services microservice.

- Waiting for input location state: The system starts at this state in which it waits for the input location so that it finds the best available ED.

- Fetching user location from database: The transition to this state happens when the user location is available in the database so the system moves from waiting for the location to fetching the location from the database.

- Waiting for user to enter location: The transition to this state happens when the student location does not exist in the users database so the system asks the user to enter their location, and therefore moves to waiting for user to enter location state.

- Searching for EDs state: The transition to this state happens when the user location is retrieved either from the database or by the user entering it manually. Now that the system has the location it is in the state of finding the best available ED location for the user.

- Displaying ED options to user: The transition to this state happens when best available ED is found and now the system moves to the state of displaying all the options to the user.

- Final state: Ending point of the ED services microservice.

### Description

# Appointment Booking State Diagram
![State Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/appointment_booking.drawio.png?raw=true)

[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2Fappointment_booking.drawio.png)
### Description
- Initial state: Starting state of the appointment booking services.

- ED selected: Once the user inputs location and/or selects their desired ED. From here, they will be prompted with two options; cancel appointment or see available appointment times.

- Cancel appointment: If the user has an existing appointment booked at their selected ED, they can choose to cancel their appointment if needed.

- Show available appointment times: If the user does not have an existing appointment booked at their selected ED, the user will be shown a selection of the selected ED’s upcoming available appointment times.

- Book appointment: The user can select one appointment time from the available selections and book the appointment by entering in their information. 

- Return appointment status: Whether the user books an appointment or cancels an appointment, they will receive a notification of their appointment status.

- Final state: The user has completed the appointment booking service and can leave Ms. Ed or choose to go to another service.

