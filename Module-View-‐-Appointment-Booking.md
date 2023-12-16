# Primary Presentation
![image](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/Appointment_Microservice_ModuleView.png)


# Element Catalog

**program.cs:**
   This file is the entry and starting point of a .NET application, it contains the code to create and configure the web application's host.
   - API Endpoints: Defines minimal API Endpoints. Those API Endpoints rely on the services set up in startup.cs. For example, one of the API requests for managing appointments might rely on an appointments database configured by Setup Service in the startup.cs file.
   - Database Connection: Setting up the database connection. which uses AppDbContext.cs to set up the defined schemas there.
   - Setup/Run Application: Initializing the application's run process.

**startup.cs:**
   - Setup Service: This file traditionally holds the configuration of services and the application request pipeline. The services set up here can include database contexts, middleware, authentication handlers, logging, and more. It uses the settings stored in appsettings.json to set up the service. It also uses the Appointment API Endpoints defined in AppointmentController.cs to have it ready when the program.cs files need to setup the API Endpoints.

**appsettings.json:**
   This file is a configuration file that can be used to store various application settings, such as database connection strings, service endpoints, and other application-specific settings.

**AppDbContext.cs:**
It defines the schema for the database and provides a programming interface for data access.

**main_misses-ed.yml:**
This file is used for deployment configuration, how files and services are built and run together. It uses the building and running commands and settings in Setup/Run Application in program.cs to setup the YML file that is going to run the application.

**AppointmentController.cs:**
Defines more complex API Endpoints related to deleting, modifying and adding to the appointments database.

# Context Diagram
![Entire System](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/entire_system.drawio.png)

[Edit with draw.io](https://app.diagrams.net/?src=about#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fentire_system.drawio)

# Variability Guide

# Rationale