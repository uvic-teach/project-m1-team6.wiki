## Deployment Diagram
![Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/deployment_diagram.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2Fdeployment_diagram.drawio.png)
### Description
Once a client’s device connects to the Mrs ED website, there are REST based API requests that will be translated through an API gateway implemented using Azure Ocelot. The gateway acts as a way to centrally handle all api requests and distribute them to the necessary microservices in our architecture. Each microservice, i.e. the ones responsible for user management, appointment booking, and ED services, will interact with its own database schema hosted using an Azure SQL Server. The microservices will retrieve the necessary data, format it, and pass it along to be displayed to the client through the frontend (website). The microservices themselves are hosted using an Azure Container App/Container registry.



### Describe and point out evidence that you have successfully deployment skeleton microservice stubs.
- still need to do this!
- show evidence of deployment for EACH microservice (include links and or screenshots)



### Team Responsibility Table
| Microservice | Team Members |
|:------------:|:------------:|
| User Management | Kai, Ollie |
| ED Services | Salma |
| Appointment Booking | Julian, Emila |