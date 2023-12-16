# Primary Presentation
![image](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/Appointment_Microservice_ModuleView.png)


# Element Catalog

**program.cs:**
   This file is the entry and starting point of a .NET application, it contains the code to create and configure the web application's host.
   - API Endpoints: Defines API Endpoints. Those API Endpoints rely on the services set up in startup.cs. For example, one of the API requests for managing appointments might rely on an appointments database configured by Setup Service in the startup.cs file.
   - Database Connection:
   - Setup/Run Application:

**startup.cs:**
   - Setup Service: This file traditionally holds the configuration of services and the application request pipeline. The services set up here can include database contexts, middleware, authentication handlers, logging, and more.

**appsettings.json:**

**AppDbContext.cs:**

**main_misses-ed.yml:**

**AppointmentController.cs:**


# Context Diagram

# Variability Guide

# Rationale