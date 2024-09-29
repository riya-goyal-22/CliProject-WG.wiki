### User Signup
- **POST** `/signup`
  - **Description**: Create a new user account.

  - **Request cURL**:
    ```bash
    curl --location 'http://localhost:8000/signup' \
      --header 'Content-Type: application/json' \
      --data-raw '{
        "username": "testUser",
        "password": "password@1234",
        "city": "delhi",
        "living_since": {
          "days": 1,
          "months": 0,
          "years": 1
        }
      }'
    ```

  - **Responses**:
    - **201**: User created successfully.
      - **Response body**:
        ```json
        {
          "code": 200,
          "message": "User created successfully",
          "data": null
        }
        ```

    - **400**: Bad Request.
      - Bad Request occurs in case of validation failure or invalid request body.
      - **Response bodies**:
        ```json
        {
          "code": 400,
          "message": "Invalid JSON body",
          "data": null
        }
        ```
        ```json
        {
          "code": 400,
          "message": "Password not strong",
          "data": null   
        }
        ``` 

    - **500**: Internal Server Error.
      - **Response body**:
        ```json
        {
          "code": 500,
          "message": "Error signing up",
          "data": null
        }
        ```
