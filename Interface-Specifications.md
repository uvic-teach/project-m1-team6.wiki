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

### updateUser

### getUser

### searchEDs

### getED

### getAppointments

### bookAppointment

### setContactInfo

### cancelAppointment
