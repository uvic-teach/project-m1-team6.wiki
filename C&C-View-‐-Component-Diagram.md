# Primary Presentation

![Component Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/Component_Diagram.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FComponent_Diagram.drawio.png)

# Element Catalog

## User Management Microservice

**Type**: Microservice

**Responsibility**:
- Manages user data and authentication.
- Interfaces with other microservices for user-related information.

**Interfaces**:
- `createUser`: Allows user registration and input of user information.
- `updateUser`: Enables modification of user account information.
- `authenticateUser`: Verifies user login credentials.
- `getUser` (for microservices): Provides user information required by other microservices.

**Parameters**:
- USER_ID (Primary Key): Unique identifier for each user.
- USERNAME: User's login identifier.
- FIRST_NAME: First name of the user.
- LAST_NAME: Last name of the user.
- PASSWORD (hashed): Securely stored user password.
- EMAIL_ADDRESS: User's email contact.
- LOCATION: Geographical location of the user.

**Behaviour Diagrams**:
- for example: UML Sequence Diagram for createUser.
- for example: UML State Machine Diagram for the lifecycle of a user account.

## ED Services
**Type**: Microservice

**Responsibility**:
- stores information on ED locations, capacities, and wait times

**Interfaces**:
- `searchEDs`: Uses user input to return preferred location.
- `getED`: Provides information on the selected ED required by Appointment Booking microservice.
- `getUser`: Uses user location to search for EDs.

**Parameters**:
- ED_ID (Primary Key): Unique identifier for each ED.
- ADDRESS: ED's address.
- LATITUDE: Coordinate of ED.
- LONGITUDE: Coordinate of ED.
- CAPACITY: Number of people.
- WAIT_TIME: Expected time for patient to stand by.

## Appointment booking
**Type**: Microservice

**Responsibility**:
- display ED's appointment schedule
- book appointments
- cancel appointments

**Interfaces**:
- `getAppointments`: Display appointment schedule and available time of the selected ED to the user.
- `bookAppointment`: Schedule an appointment in an available time slot.
- `cancelAppointment`: Cancel a scheduled appointment.
- `setContactInfo`:  Input a preferred contact information for appointment notifications. This can be done manually or by using `getUser` if logged in.

**Parameters**:
- APPOINTMENT_ID (Primary key): Unique identifier for each appointment.
- ED_ID (Foreign Key): Primary key from ED Services microservice.
- USER_ID (Foreign key): Primary key from User Management microservice.
- APPOINTMENT_TIME: Time of appointment.

# Context Diagram
![Context Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/contextDiagram1.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FcontextDiagram1.drawio.png)

# Variability Guide
N/A

# Rationale
This view shows a high level perspective of how the entire Mrs. ED system functions. Mrs. ED was broken into 3 microservices that service the user linearly so that each microservice can function as independently as possible. 