# Milestone 3 Implementation of Mrs ED 

This page documents the state of Mrs ED's implementation at the time of Milestone 3. The final implementation of the system completed in Milestone 4 has been built on the implementation done for this sprint. The implementation demonstration video can be seen here: [Demonstration Video](https://github.com/uvic-teach/project-m1-team6/wiki/Demonstration-Video)

## Home Page
<img width="850" alt="Screenshot 2023-12-16 at 9 19 39 PM" src="https://github.com/uvic-teach/project-m1-team6/assets/117393086/261d3d25-d7b4-4b8d-8c6a-3a7e96c025e2">

### Description:
The home page of the Mrs ED website completed with basic functionality. Buttons created that link to the virtual triage, ED Service, and Appointment booking pages. Navigation bar includes buttons that link to each page and display the current page the user is on.
 
## ED Services
<img width="800" alt="Screenshot 2023-12-16 at 9 20 28 PM" src="https://github.com/uvic-teach/project-m1-team6/assets/117393086/9629fc34-5a34-4552-9694-91c9e44e0873">

### Description:
ED Services page created with basic setup. Database tables containing mock ED data has been created but not yet linked to the site. ED Services microservice has been setup with required table entries and interfaces to be implemented in Milestone 4. This page will use the `getUser` interface to fetch user data from the User Management microservice.

## Appointment Booking
<img width="800" alt="Screenshot 2023-12-16 at 9 20 55 PM" src="https://github.com/uvic-teach/project-m1-team6/assets/117393086/9803be5f-6cc9-4bad-b384-9665a5db8456">

### Description:
Appointment Booking page created with basic setup. Link to this page are found on the navigation bar that is accessible on all pages of the site. Button on the home page also links to this page. Database table containing mock appointment data has been created but not yet linked to the site. This microservice will use the `getUser` interface to fetch user data from the User Management microservice and the `getED` interface from the ED Services microservice to fetch the ED data required to book an appointment. 

## User Management
<img width="800" alt="Screenshot 2023-12-16 at 9 21 21 PM" src="https://github.com/uvic-teach/project-m1-team6/assets/117393086/973aa0e9-8b5f-43c2-85a1-397fb9b3e9de">

### Description:
User Management page has been created with basic setup. In Milestone 4 this microservice will be implemented for the log-in page that will allow users to sign in. The database table for this microservice has been set up and contains mock user data. A user can create an account and their information will be saved to the user database. A button on the home page links to this page, as well as a button on the navigation bar that is accessible on all pages of the site. This microservice will provide user data to the ED Services and Appointment Booking microservices, using the `getUser` interface that it provides. 
