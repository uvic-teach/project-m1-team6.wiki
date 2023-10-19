# User Management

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

# ED Services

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

  - **Endpoint**: `ed/info`
  - **HTTP Method**: GET
  - **Description**: Get information about selected ED for appointment booking microservice
  - **Request Parameters**: 
    - ED_ID (string, required)
  - **Response**: 
    - Status Code 200 (OK) - fetching ED information was successful
    - Status Code 400 (Bad Request) - invalid request (incorrect or missing ED_ID)
    - Status Code 404 (Not Found) - couldn't find requested ED
    - Body - ED wait time 

# Appointment Booking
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

  - **Endpoint**: `appointment/contact`
  - **HTTP Method**: PUT
  - **Description**: Add user contact info to appointment
  - **Request Parameters**: 
    - USER_ID (string, required)
    - APPOINTMENT_ID (string, required)
    - EMAIL_ADDRESS
    - PHONE_NUMBER
  - **Response**: 
    - Status Code 200 (OK) - contact info successfully set
    - Status Code 400 (Bad Request) - invalid request (incorrect or missing USER_ID or APPOINTMENT_ID)
    - Status Code 404 (Not Found) - couldn't find appointment
    - body - APPOINTMENT_ID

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

***