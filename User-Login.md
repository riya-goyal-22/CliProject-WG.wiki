# User Login
- **POST** `/users/login`
  - **Description**: Authenticate a user and log them in.
  - **Request cURL**:
    ```json
    curl --location 'http://localhost:8000/login' \
    --header 'Content-Type: application/json' \
    --data-raw '{
     "username":"testUserUsername1",
     "password":"password@1234"
    }'
    ```
  - **Responses**:
    - `200`: Login Successful.
     -**Response body**:
      ```
       
      ```
    - `401`: Unauthorized.
