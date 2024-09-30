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
          "message": "User created successfully",
          "code": 200,
          "data": null
        }
        ```

    - **400**: Bad Request.
      - Bad Request occurs in case of validation failure or invalid request body.
      - **Response bodies**:
        ```json
        {
          "message": "Invalid JSON body",
          "code": 4400,
          "data": null
        }
        ```
        ```json
        {
          "message": "Password not strong",
          "code": 4400,
          "data": null   
        }
        ``` 

    - **500**: Internal Server Error.
      - **Response body**:
        ```json
        {
          "message": "Error signing up",
          "code": 5500,
          "data": null
        }
        ```
