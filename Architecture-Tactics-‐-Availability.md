###  1. Check list 

Allocation of Responsibility
- Which units need to be highly available: \
Each microservice (User management, ED services, and Appointment booking) needs to be highly available as they are crucial for the system to function.
- Who detects/repairs/prevents failures: \
The exception detection, exception handling, and exception prevention will detect, repair, and prevent failures.

Coordination Model
- Who coordinates work under faulty conditions: \
The exception handling will coordinate work under faulty conditions.
- Who coordinates repairs and reintroductions: \
Database backups are locally-redundant (copies are stored in a zone). The backups can be used for repairs and reintroductions.

Data Model
- What data needs to be highly available: \
The available ED’s is the main data that needs to be highly available because that’s the main information the patient needs to know by going into the website and undergoing the triage.
- What failures may arise from data unavailability/incorrectness: \
Wrong ED data might redirect patients to the wrong ED, one that is highly loaded at that time or one that is very far from where they live.
- Can faulty data be ignored, cached or recovered: \
Faulty data cannot be ignored as it can lead to system failure and other problems. Caching can be put in place to display the last known data in the case that new data is unavailable.

Mapping Elements
- Which artifacts can produce faults: \
Faults can come from the databases, microservices, external dependencies such as information on ED wait times and appointment schedules. Within a database, faults can occur if there is incorrect data manipulation or design.
- How can they be reconfigured (and how quickly): \
Identify the fault, isolate the faulty component from the system, fix, test, and redeploy. Ensure the component is monitored. A protocol and strategy should be developed for dealing with faults so that the system can still function without the component responsible for the faults

Resource Management
- What resources need to be highly available: \
The ED services that depend on the ED data as mentioned above, needs to be highly available to get the right ED for the patient
- Can we predict unavailability: \
Using webapps, API’s and databases in azure makes it easy to check if the connection between components is not working and whether all services are available or not.

Binding Time
- Is availability plan working for all variations to choose from: \
The availability plan should work for all variations, such as the different microservices, databases and external dependencies.
- What about binding mechanism’s availability: \
Mechanisms executed when a decision is made may also not be available all the time. The binding mechanism is essential for the availability of the system and microservices.

Choice of Technology: \
Azure, SQL databases

### 2. Selected architecture tactics 
- Detect faults: exception detection, monitor
- Recover from faults: exception handling
- Prevent faults: exception prevention

### 3. How this tactic is manifested in your design
### 4. How you plan to test whether your quality attribute objective will be met