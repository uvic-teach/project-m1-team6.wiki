# Check List 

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

# Selected Architecture Tactics 
- Detect faults: exception detection, monitor
- Recover from faults: exception handling
- Prevent faults: exception prevention




# Design Manifestation and Testing

## User Management 
### Exception Detection:
- Manifestation in Design: Implement input validation to identify and reject invalid data during registration and account update processes
- Testing: Simulation of a database failure/unavailability to test the detection of the database failure and trigger of the exception handling mechanism. System logs will be monitored to check timing of detection and handling.

### Recovery Mechanism:
- Manifestation in Design: Implement exception handling that logs events, triggers notifications, and allows the system to continue
- Testing: Disrupt the connection between User Management and one of the other microservices such as Appointment Booking. Verify by monitoring recovery time and measures taken to restore proper communication.

### Preventive Measures:
- Manifestation in Design: Implement input validation in database so that invalid data is not stored 
- Testing: Introduce invalid user information to createUser and authenticateUser interfaces and confirm that the system prevents invalid registration and login. 

***


## ED Services
### Exception Detection:
- Manifestation in Design: Implement error-handling when ED data is unavailable with appropriate response
- Testing: Simulation of a failure in getting real-time ED information. View system logs and verify that the microservice detects the failure and responds appropriately using system logs.

### Recovery Mechanism:
- Manifestation in Design: Design recovery of microservice to function on its own and restore connection following communication disruptions
- Testing: Disrupt the connection between ED Services and User Management (through the getUser interface). Verify by monitoring recovery time and measures taken to restore proper communication.

### Preventive Measures:
- Manifestation in Design: Input validation to prevent retrieval of invalid ED information
- Testing: Input invalid parameters when attempting to retrieve ED information and ensure that the microservice prevents the retrieval of ED information. Verify that the system rejects requests with incorrect parameters.

***


## Appointment Booking

### Exception Detection:
- Manifestation in Design: Implement checks that handle identified errors with the scheduling of appointments to ensure such issues are both detected and responded to
- Testing: Simulation of appointment database unavailability and ensure that the microservice properly detects and handles the unavailability. Verify using logs and metrics such as time stamps to confirm the exception was handled appropriately.


### Recovery Mechanism:
- Manifestation in Design: Implementation of a fallback mechanism to be activated in the case of a fault. This can keep the system accessible by providing users with cached or secondary data until the system can resume normal function.
- Testing: Disable the appointment booking microservice and evaluate how the system restores to normal function. This will be monitored by checking the system's recovery time.

### Preventive Measures:
- Manifestation in Design: Validation checks on appointment booking requests that prevents scheduling with invalid data
- Testing: Input invalid parameters when attempting to book an appointment. Confirm that the system rejects/prevents the booking of appointments with invalid data (such as a past date).
