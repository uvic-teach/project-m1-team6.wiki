# Primary Presentation
![Module View](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/User_Microservice_ModuleView.png)
# Element Catalog




`program.cs:`
  
- This file is the entry and starting point of a .NET application, it contains the code to create and configure the web application's host.
- API Endpoints: Defines minimal API Endpoints. Those API Endpoints rely on the services set up in startup.cs. For example, one of the API requests for managing appointments might rely on a users database configured by Setup Service in the startup.cs file.
- Database Connection: Setting up the database connection. which uses AppDbContext.cs to set up the defined schemas there.
- Setup/Run Application: Initializing the application's run process.

***

`startup.cs`:
- Description: Configuration class for setting up and configuring services during application startup.
- Responsibilities: Configuring database connections, services, middleware, and defining application startup behaviour.
- Sets up Swagger for API documentation.
- Defines middleware for HTTPS redirection, static files, and routing.
- Manages application endpoints and authorization.

***

`appsettings.json`:
   This file is a configuration file that can be used to store various application settings, such as database connection strings, service endpoints, and other application-specific settings.

***

`AppDbContext.cs`:
- Description: Entity Framework DbContext class representing the application's database connection.
- Responsibilities: Defines the database context, sets up the DbSet for User entities.


***

`main_misses-ed.yml`:
- Description: config file that describes how the server boots up the application. Main entry point for the application.
- Responsibilities: Configuring services, setting up the database, handling requests, and managing the application's lifecycle. Defines routes for controllers and sets up fallback to index.html
***


`UserController.cs`:
- Description: Controller responsible for handling user-related HTTP requests.
- Responsibilities: Implements CRUD operations for user entities.
- Implements methods for handling user-related HTTP requests.
- Uses _UserService to interact with the user data.

***


# Context Diagram
![Entire System](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/entire_system.drawio.png)

[Edit with draw.io](https://app.diagrams.net/?src=about#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fentire_system.drawio)

# Variability Guide
N/A

# Rationale
The final design of the user management microservice implemented google authentication for the creation of user accounts. This decision, chosen over alternatives like email-based logins or account setup saved through Mrs ED, aligns with user preferences and reduces credential management. The choice considers the widespread use of Google accounts, ensuring a familiar experience for many users. Privacy and security constraints were addressed, making this decision a user-friendly and secure solution. Additionally, the guest user option is available for users who prefer not to log in.
