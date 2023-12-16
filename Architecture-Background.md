# Problem Background

## System Overview
Mrs ED is a patient-centric system tailored to address challenges in overcrowded emergency departments. Users, specifically patients, can register and log in to the system via the website. Patients have the ability to check the load of emergency departments (EDs) in their area, undergo virtual triage for swift assessments, and book ED appointments online, speeding up the process and minimizing wait times. The system focuses on enhancing the patient experience and optimizing the use of emergency department resources.

The system operates through three critical microservices: User Management, ED Services, and Appointment Booking. Users can access the User Management microservice for account creation, profile updates, and authentication. The ED Services microservice acts as the central hub for real-time Emergency Department information, providing accurate and timely ED data for patients. Additionally, the Appointment Booking microservice allows users to schedule appointments online, reducing the number of patient visits to the ED and optimizing the use of emergency department resources. Together, these microservice create an integrated healthcare system, making it easier for users to access emergency services while enhancing the efficiency of healthcare operations.


## Context
The software architecture of Mrs ED is designed to enhance patient experiences and optimize emergency department resources. Serving as a critical component in the healthcare ecosystem, it allows user-friendly interactions between patients and emergency services. The architecture ensures smooth data exchange, user authentication, and real-time retrieval of information. 



# Solution Background
## Architectural Approaches
The MsED system was broken into 3 independently deployable microservices. Each microservice runs separate processes and allows the system to be scalable, resilient to failures, and promotes CI/CD. MsED uses the Model-View-Controller pattern (MVC) to ensure usability. Users can interact with the views through web components. The views use models defined by controllers.

## Mapping Requirements to Architecture
*** 
Use Case #1: A patient completes a virtual triage and checks ED loads for an in person triage

Addressed Requirements: This scenario involves the User Management microservice for patient login and the Virtual Triage feature, which is part of the ED Services microservice. The architecture ensures seamless authentication and access to real-time ED loads, contributing to an efficient in-person triage process.


***
Use Case #2: Patient logs in, completes a virtual triage, checks the ED loads and books an appointment

Addressed Requirements: This use case engages the User Management, ED Services, and Appointment Booking microservices. Patient login and virtual triage are handled by User Management and the virtual triage feature. Checking ED loads involves the ED Services microservice, and the Appointment Booking microservice facilitates the appointment scheduling process.


***
Use Case #3: Patient logs in, undergoes a virtual triage but doesn't need to visit the ED after

Addressed Requirements: User Management and ED Services are key in this scenario. Patient login is managed by User Management, and the virtual triage determines that no ED visit is necessary.

***
Use Case #4: Create an account

Addressed Requirements: This use case is centred around the User Management microservice, handling account creation. The architecture ensures a smooth process for users to establish and manage their accounts.

***
Use Case #5: Patient books an ED appointment without a Mrs. ED account

Addressed Requirements: The Appointment Booking microservice is the focal point for this use case. Patients can navigate through the architecture as a guest user, allowing them to book an appointment without creating an account.

***
Use Case #6: CTAS2 Patient uses Virtual Triage

Addressed Requirements: The Virtual Triage feature addresses the needs of CTAS2 patients. The architecture contains a specialized triage process for efficient handling of specific patient cases.
