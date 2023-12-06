# Primary Presentation
![Deployment Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/deployment_diagram.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2Fdeployment_diagram.drawio.png)

# Element Catalog
| Element        | Description |
|----------------|-------------|
|User's computer |Hosts web browser|
|Web Browser     |Hosts Mrs. ED website|
|Mrs. ED Website |Connects by REST API to the API Gateway |
|API Server      |Hosts API Gateway component |
|API Gateway     |Connects by REST API to each microservice |
|Azure Deployment|Deploys each microservice and SQL server databases|
|SQL Server Databases|Used by each microservice to store information|

# Context Diagram
N/A

# Variability Guide
N/A

# Rationale
N/A