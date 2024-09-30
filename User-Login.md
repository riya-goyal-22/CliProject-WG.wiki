# User Login
- **POST** `/login`
  - **Description**: Authenticate a user and log them in.

  - **Request cURL**:
    ```bash
    curl --location 'http://localhost:8000/login' \
      --header 'Content-Type: application/json' \
      --data-raw '{
        "username": "testUserUsername1",
        "password": "password@1234"
      }'
    ```

  - **Responses**:
    - **200**: Login Successful.
      - **Response body**:
        ```json
        {
          "message": "User logged in successfully",
          "code": 200,
          "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3Mjc1OTQ3NTUsImlkIjoiNTBjMjBjNzQtN2UyOS0xMWVmLTllNjQtOWNiNmQwYmFkY2ZhIiwic3ViIjoidGVzdFVzZXJVc2VybmFtZTEifQ.lEcDNx9OiGaxAlMHCVXitDP9OBB5gW5glhbDZOU6m2k"
        }
        ```

    - **401**: Unauthorized.
      - **Response body**:
        ```json
        {
          "message": "invalid Account credentials",
          "code": 3300,
          "data": null
        }
        ```
    - **500**: Internal server error.
      - **Response body**:
        ```json
        {
          "message": "internal server error",
          "code": 5500,
          "data": null
        }
        ```
