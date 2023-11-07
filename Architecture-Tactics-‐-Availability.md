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
- What data needs to be highly available:
- What failures may arise from data unavailability/incorrectness:
- Can faulty data be ignored, cached or recovered:

Mapping Elements
- Which artifacts can produce faults:
- How can they be reconfigured (and how quickly):

Resource Management
- What resources need to be highly available:
- Can we predict unavailability:

Binding Time
- Is availability plan working for all variations to choose from:
- What about binding mechanism’s availability:

Choice of Technology:

### 2. Selected architecture tactics 
- Detect faults: exception detection, monitor?
- Recover from faults: exception handling
- Prevent faults: exception prevention

### 3. How this tactic is manifested in your design
### 4. How you plan to test whether your quality attribute objective will be met