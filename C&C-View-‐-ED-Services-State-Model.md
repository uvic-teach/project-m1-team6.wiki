# Primary Presentation
![State Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/ED_Services_SD.drawio.png?raw=true)

[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FED_Services_SD.drawio.png)

# Element Catalog
|Element                             | Description |
|------------------------------------|-------------|
|Waiting for input location          |Idle state until user performs an action or user enters an invalid location
|Fetching user location from database|Gets data from the database
|Searching for EDs                   |Looks for the best EDs (based on distance, wait times, etc.)
|Displaying ED options to user       |Shows the ED results to users

# Context Diagram
![Context Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/contextDiagram1.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FcontextDiagram1.drawio.png)

# Variability Guide
N/A

# Rationale
This view was designed to be as efficient as possible and minimizes the number of processes.