# Primary Presentation

![Component Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/Component_Diagram.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FComponent_Diagram.drawio.png)

# Element Catalog
## User Management
User Management is a subsystem consisting of a user database that stores user data and is responsible for user login, user registration. Functions include:
* create a user 
* update a user
* authenticate a user
* get a user, which provides user information required by ED Services and Appointment Booking microservices.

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