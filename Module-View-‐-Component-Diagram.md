# Primary Presentation

![Component Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/Component_Diagram.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FComponent_Diagram.drawio.png)

# Element Catalog

## User Management Microservice

**Type**: Microservice

**Responsibility**:
- Manages user data and authentication.
- Interfaces with other microservices for user-related information.

**Key Properties**:
- USER_ID (Primary Key): Unique identifier for each user.
- USERNAME: User's login identifier.
- FIRST_NAME: First name of the user.
- LAST_NAME: Last name of the user.
- PASSWORD (hashed): Securely stored user password.
- EMAIL_ADDRESS: User's email contact.
- LOCATION: Geographical location of the user.

**Interfaces**:
- `createUser`: Allows user registration and input of user information.
- `updateUser`: Enables modification of user account information.
- `authenticateUser`: Verifies user login credentials.
- `getUser` (for microservices): Provides user information required by other microservices.

**Behaviour Diagrams**:
- for example: UML Sequence Diagram for createUser.
- for example: UML State Machine Diagram for the lifecycle of a user account.

## ED Services
ED Services consists of a ED database that stores information on ED locations, capacities, and wait times. Functions include:
* search ED
* get ED

## Appointment booking
Appointment Booking consists of an appointment database and is responsible for displaying an ED's appointment schedule, booking appointments, and cancelling appointments. Functions include:
* get appointment
* book appointment 
* cancel appointment
* set contact information

# Context Diagram
N/A

# Variability Guide
N/A

# Rationale
N/A