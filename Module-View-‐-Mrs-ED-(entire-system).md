# Primary Presentation
![Entire System](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/entire_system.drawio.png)

[Edit with draw.io](https://app.diagrams.net/?src=about#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fentire_system.drawio)

# Element Catalog
### User Management Microservice
This microservice does not use other microservices but it provides user information to ED Services and Appointment Booking.

### ED Services Microservice
This microservice provides information to Appointment Booking about ED capacities.

### Appointment Booking Microservice
This microservice relies on information given from ED Services to book or cancel appointments.

# Context Diagram
N/A

# Variability Guide
N/A

# Rationale
This system is designed so that each microservice is as independent as possible and can still run in the case that the other microservices are unavailable.