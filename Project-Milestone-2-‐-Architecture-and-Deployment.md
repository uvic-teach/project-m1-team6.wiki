# Design - Component & Connector View


![Component Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/Component_Diagram.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FComponent_Diagram.drawio.png)

## Description:

This system is composed of a main website interface and three microservices; User Management, ED Services, and Appointment Booking. The description below outlines the main functions and interfaces of each microservice.


### User Management

User Management is a subsystem consisting of a user database that stores user data and is responsible for user login, user registration.

Provided interfaces for users: `createUser`, `updateUser`, and `authenticateUser`
* `createUser` is used for user registration and allows the user to input information for the fields stored in the user database
* `updateUser` allows the user to modify their account information
* `authenticateUser` verifies if a user is valid by checking their log-in credentials in the user database

Provided interface for microservices: `getUser`
* `getUser` provides user information required by ED Services and Appointment Booking microservices.  

Fields stored in the user data table: `USER_ID` (Primary Key), `USERNAME`, `FIRST_NAME`, `LAST_NAME`, `PASSWORD` (hashed), `EMAIL_ADDRESS`, and `LOCATION`


### ED Services
ED Services consists of a ED database that stores information on ED locations, capacities, and wait times.

Provided interfaces for users: `searchEDs`
* `searchEDs` allows users to input their preferred location. Location can be inputted manually by the user or be grabbed from User Management using `getUser` if the user is logged in to their account

Provided interfaces for microservices: `getED`
* `getED` provides information on the selected ED that is required by the Appointment Booking microservice

Required interface from Account Management: `getUser`
* `getUser` is required to find near-by EDs based on the user's location saved in Account Management's user database

Fields stored in the ED data table: `ED_ID` (Primary Key), `ADDRESS`, `LATITUDE`, `LONGITUDE`, `CAPACITY`, and `WAIT_TIME`

### Appointment Booking
Appointment Booking consists of an appointment database and is responsible for displaying an ED's appointment schedule, booking appointments, and cancelling appointments

Provided interfaces for users: `getAppointments`, `bookAppointment`, `cancelAppointment`, and `setContactInfo`
* `getAppointments` displays the appointment schedule and availabilities of the selected ED to the user 
* `bookAppointment` allows users to schedule an appointment in an available time slot 
* `cancelAppointment` allows users to cancel a scheduled appointment
* `setContactInfo` allows users to input their preferred contact information for appointment notifications. Contact information can be inputted manually by the user or be fetched from User Management using `getUser` if the user is logged in to their account

Required interface from Account Management: `getUser`
* `getUser` is required for the user's contact information saved in Account Management's user database

Required interface from ED Services: `getED`
* `getED` provides information for the selected ED required to get appointment schedules

Fields stored in the ED Appointments table: `APPOINTMENT_ID` (Primary key), `ED_ID` (Foreign Key), `USER_ID` (Foreign key), `APPOINTMENT_TIME`


***


### Sequence Diagrams
Sequence Diagrams for each Scenario (each use case) and textual description
***
Use Case #1: A patient checks ED loads after Virtual Triage

![Use Case 1 Sequence Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/UC1_Sequence_Diagram.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FUC1_Sequence_Diagram.drawio.png)

Description:

This use case describes a user who undergoes a virtual triage and then is asked to come to the hospital, maybe for an in person triage, etc. so this user has to check the ED loads first. The user starts by opening the website, the user doesn’t have an account so they continue as a guest without logging in. The user chooses the "virtual triage" option and the frontend page fetches the triage questions from the "virtual triage" component and shows it to the user. Then the user answers the questions, sends the answers back to the "virtual triage" component which evaluates the answers and sends back the results. The results show that the user is asked to visit the hospital for an in person triage so they have to check the ED loads in case they end up needing to visit the ED. The user chooses the to find an ED through the "Find ED" component which sends the user address to the "ED Services" microservices which fetches the right ED from the ED database. The available options are shown to the user. The user decides on which one they are going to and then they exist the website.

***
Use Case #2: End to end 

![Use Case #2](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/UC2_Sequence_Diagram.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FUC2_Sequence_Diagram.drawio.png)

Description:

This use case sequence diagram covers end to end use of the entire Mrs Ed system. Upon visiting the Mrs ED website, the patient will register an account (if one does not already exist) and login. To do this, the frontend will communicate with the User Management microservice, which will in turn communicate with the User Database. Next, the patient will complete the virtual triage; an online questionnaire that uses a decision tree to figure out what level of care the patient requires. In this use case, the virtual triage decides that the patient should book an appointment at an ED. The patient will use the ED Services microservice to choose an ED from the ED Database that is close to them and has a low wait time. Once the ED has been chosen, the patient can use the Appointment Booking microservice to book an appointment at the chosen ED with the Appointment Database, and will receive a confirmation of their appointment. 

***
Use Case #3: Patient logs in and undergoes a virtual triage

![Use Case 3 Sequence Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/UC3_Sequence_Diagram.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FUC3_Sequence_Diagram.drawio.png)

Description:

This use case describes a user who logs in to the system, undergoes a virtual triage but doesn’t need to visit the hospital or the ED after. The user opens the website and logs in. The "User Management" microservice checks the user database to authenticate the user and then grants the user access. Then the user chooses the virtual triage option and the "Virtual Triage" component fetches the triage questions and shows it to the user. Then the user answers the questions, sends the answers back and waits for the results. The results show that the user doesn’t need to visit the hospital. The user logs out and exits the website.

***
Use Case #4: Patient creates a Mrs ED account

![Sequence Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/UC4_Sequence_Diagram.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FUC4_Sequence_Diagram.drawio.png)

This sequence diagram shows a user creating an account with Mrs ED. The user starts by opening the Mrs ED website. Next, the user clicks on the “Sign Up” button and is prompted to enter account information from User Management. Upon filling out the account information, the User Database will create the user’s account. From here, the registration will either complete or fail. In the case of a successful registration, the user will be redirected to the login page and Mrs ED website will display “You have been registered!” If the registration fails, the User Management will display an error message such as username or email already used.

***
Use Case #5: Patient books an ED appointment without an account

![Sequence Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/UC5_sequence_diagram.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FUC5_sequence_diagram.drawio.png)

Description:

This sequence diagram shows the patient searching and booking an ED appointment as a guest user of Mrs ED. First, the patient goes onto the Mrs ED site, and inputs their location and search radius to the ED services. The ED database will search nearby EDs within the specified radius and return the found EDs and their current loads. From there, the patient can select an ED and the Appointment Database will retrieve and return the available appointment times at the ED. Appointment booking will display the available appointment slots to the patient which will then select a time and enter in their information (i.e name, email address etc). After, the appointment will be booked and the data stored in the Appointment Database. Lastly, a confirmation email will be sent to the patient with all relevant information.

***
Use Case #6: CTAS2 Patient uses Virtual Triage

![Use Case #6](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/UC6_Sequence_Diagram.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2FUC6_Sequence_Diagram.drawio.png)

Description:

This use case sequence diagram covers use of the Mrs Ed system up to check the loads of nearby EDs. Upon visiting the Mrs ED website, the user will register an account (if one does not already exist) and login. To do this, the frontend will communicate with the User Management microservice, which will in turn communicate with the User Database. Next, the patient will complete the virtual triage; an online questionnaire that uses a decision tree to figure out what level of care the patient requires. In this use case, the virtual triage decides that the patient should seek immediate care at an ED. If the patient wants to use the website to find the nearest ED, they can use the ED Services microservice to choose an ED from the ED Database that is close to them and has a low wait time. After this point, the patient leaves the Mrs Ed website and makes their way to the ED.

***

# Allocation View

![Sequence Diagram](https://github.com/uvic-teach/project-m1-team6/blob/main/diagrams/deployment_diagram.drawio.png?raw=true)
[Edit with draw.io](https://app.diagrams.net/#Huvic-teach%2Fproject-m1-team6%2Fmain%2Fdiagrams%2Fdeployment_diagram.drawio.png)

- UML Deployment Diagram and textual description of chosen deployment technologies (per microservice). Describe and point out evidence that you have successfully deployment skeleton microservice stubs.



- Team responsibility table showing which team members work on which microservice component

| Microservice | Team Members |
|:------------:|:------------:|
| User Management | Kai, Ollie |
| ED Services | Salma |
| Appointment Booking | Julian, Emila |

# Interface specifications
- Documentation for each interface or links to external site like Postman or Swaggerhub

### createUser
  - **Endpoint**: `user/create`
  - **HTTP Method**: POST
  - **Description**: Create a new user account
  - **Request Parameters**: 
     - username (string, required)
     - password (string, required)
     - email (string, required)
  - **Response**: Status Code 201 (Created) - User account successfully created

### updateUser
  - **Endpoint**: `user/update`
  - **HTTP Method**: PUT
  - **Description**: Update user account info
  - **Request Parameters**: 
     - user_id(integer, required)
     - username (string, required)
     - password (string, required)
     - email (string, required)
  - **Response**: Status Code 200 (OK) - User account successfully updated


### authenticateUser
  - **Endpoint**: `user/authenticate`
  - **HTTP Method**: POST
  - **Description**: Authenticate a user's login credentials
  - **Request Parameters**: 
     - username (string, required)
     - password (string, required)
  - **Response**: 
     - Status Code 200 (OK) - Authentication successful
     - Status Code 401 (Unauthorized) - Authentication failed


### getUser

  - **Endpoint**: `user/info`
  - **HTTP Method**: GET
  - **Description**: Get information about current user
  - **Request Parameters**: 
    - user_id (string, required)
  - **Response**: 
    - Status Code 200 (OK) - fetching user's information was successful
    - Status Code 400 (Bad Request) - invalid request (incorrect or missing user_id)
    - Status Code 404 (Not Found) - couldn't find requested user
    - Body - User information 

### searchEDs

  - **Endpoint**: `ed/search`
  - **HTTP Method**: GET
  - **Description**: Get available EDs according the user address
  - **Request Parameters**: 
    - address (string, required)
  - **Response**: 
    - Status Code 200 (OK) - fetching available EDs was successful
    - Status Code 400 (Bad Request) - invalid request (incorrect or missing address)
    - Status Code 404 (Not Found) - couldn't find any available EDs
    - Body - list of nearby available EDs

### getED

  - **Endpoint**: ed/info
  - **HTTP Method**: GET
  - **Description**: .....
  - **Request Parameters**: 
    - .....
  - **Response**: 
    - ......

### getAppointments

  - **Endpoint**: `appointment/info`
  - **HTTP Method**: GET
  - **Description**: Get available EDs according the user address
  - **Request Parameters**: 
    - address (string, required)
  - **Response**: 
    - Status Code 200 (OK) - fetching available EDs was successful
    - Status Code 400 (Bad Request) - invalid request (incorrect or missing address)
    - Status Code 404 (Not Found) - couldn't find any available EDs
    - Body - list of nearby available EDs

### bookAppointment

  - **Endpoint**: `appointment/book`
  - **HTTP Method**: POST
  - **Description**: create a new appointment based on information entered by the user
  - **Request Parameters**: 
    - name(string, required)
    - email (string, required)
    - services_card_number (integer, required)
    - phone_number (integer, required)
  - **Response**: 
    - Status Code 201 (Created) - successfully booked an appointment
    - Status Code 400 (Bad Request) - invalid request (invalid user information)
    - Body - Appointment ID

### setContactInfo

  - **Endpoint**: 
  - **HTTP Method**: ....
  - **Description**: ....
  - **Request Parameters**: 
    - .....
  - **Response**: 
    - ....

### cancelAppointment

  - **Endpoint**: `appointment/cancel`
  - **HTTP Method**: DELETE
  - **Description**: Cancel an appointment
  - **Request Parameters**: 
    - appointment_id (integer, required)
  - **Response**: 
    - Status Code 200 (OK) - appointment was successfully created
    - Status Code 400 (Bad Request) - invalid request (invalid appointment ID)
    - Status Code 404 (Not Found) - appointment id not found, couldn't delete corresponding appointment


**TEMPLATE???**

**API Name:** WeatherInfo API

**Base URL:** `https://api.weatherinfo.com`

**Authentication:** The API requires an API key for authentication, which can be passed as an API key header.

**Endpoints and Methods:**

1. **Get Current Weather**
   - **Endpoint:** `/weather/current`
   - **HTTP Method:** GET
   - **Description:** This endpoint allows you to retrieve the current weather conditions for a specific location.
   - **Parameters:**
     - `city` (string, required): The name of the city for which you want to retrieve weather information.
     - `country` (string, optional): The two-letter country code for more precise location identification.
   - **Response:**
     - Status Code 200 (OK) - Returns a JSON object with current weather data, including temperature, humidity, wind speed, and weather conditions.

2. **Get Weather Forecast**
   - **Endpoint:** `/weather/forecast`
   - **HTTP Method:** GET
   - **Description:** This endpoint allows you to retrieve a weather forecast for a specific location.
   - **Parameters:**
     - `city` (string, required): The name of the city for which you want a weather forecast.
     - `country` (string, optional): The two-letter country code for location identification.
     - `days` (integer, optional): The number of days into the future for the forecast (e.g., 1 for tomorrow, 5 for a five-day forecast).
   - **Response:**
     - Status Code 200 (OK) - Returns a JSON object with the weather forecast data for the specified location and time frame.

**Error Handling:**
- The API should provide meaningful error responses with appropriate HTTP status codes, such as 400 Bad Request for missing or invalid parameters and 401 Unauthorized for authentication errors.

**Rate Limiting:**
- The API may implement rate limiting to control the number of requests a client can make in a given time frame. For example, it might allow 100 requests per hour per API key.

**Versioning:**
- The API might use versioning in the URL (e.g., `/v1/weather/current`) to ensure backward compatibility as the API evolves.

**Documentation:**
- The API should be well-documented, including descriptions of endpoints, input parameters, response formats, and example requests and responses. It's common to use tools like Swagger or OpenAPI to create interactive documentation for the API.

This is just a simple example of an API interface for a weather service. Real-world APIs can be more complex and may support additional features, such as search, geolocation, or historical weather data. The key to a well-designed API interface is clarity, consistency, and ease of use for developers who want to integrate with the service.

# Contribution summary
- Explain which team member contributed what to this milestone

Salma: Use case Sequence Diagrams 1 and 3, Interfaces Documentation, Modifying use cases

Emila: Use case Sequence Diagram 5, Deployment Diagram, modifying use cases

Oliver:

Kai: 

Julian:
***
