# Primary Presentation
![Module View](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/ED_Microservice_ModuleView.png)

# Element Catalog
| Element             | Description |
|---------------------|-------------|
|Program.cs           |Contains API endpoints, DB connection, setup/run application |
|API Endpoints        |Defined by program.cs. Uses setup service to |
|Database connection  |Creates database connection|
|Setup/Run application|Used by main yml to launch application|
|Startup.cs           |Contains startup service |
|Startup Service      |Uses appsettings.json and EDController.cs to set up microservice|
|Appsettings.json     |Sets up logging preferences. Different log levels are for different components, and allows all hosts to access the application|
|AppDbContext.cs      |Defines a DB context class. Used by DB connection to create DB connection.
|main_misses-ed.yml   |Config file that describes how the server boots up the application
|EDController.cs      |Defines EDController API controller 

# Context Diagram
![Entire System](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/entire_system.drawio.png)

[Edit with draw.io](https://app.diagrams.net/?src=about#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fentire_system.drawio)

# Variability Guide

# Rationale