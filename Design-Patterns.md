## Common patterns

Our microservices will use the Model-View-Controller pattern (MVC) to ensure usability. The misses ed website will be made up of components that the user can interact with (views), these views will use various entities (models) which will be defined by controllers. We will also make use of State as a behavioral pattern to allow our components to change their behavior when their internal state changes.


## User Management

For the User Management Microservice, we decided to use the singleton pattern to instantiate only one instance of the connection to our database. This will cut down on unwanted overhead by minimizing the amount of connections generated each time the database is accessed.


## ED Services

For the ED Services Microservice, we will be using the decorator pattern to allow our models to be updated based on changing requirements. With this design pattern, we can wrap our base model with additional data fields as needed.


## Appointment Booking

For the Appointment Booking Microservice we will be using the Observer design pattern. This pattern will be used to watch for changes to the appointments database posted by users, which will then notify the microservice to update the state of available appointments.


