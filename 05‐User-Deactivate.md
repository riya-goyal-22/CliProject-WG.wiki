# User Deactivate

- **POST** `/api/user/deactivate`
  - **Description**: Authenticate a user and deactivate their account.

  - **Request cURL**:
    ```bash
    curl --location --request POST 'http://localhost:8000/api/user/deactivate' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3Mjc0MjA5OTcsImlkIjoiMTFlNmI0YTktNzgzMC0xMWVmLTk0YjctOWNiNmQwYmFkY2ZhIiwic3ViIjoiYWRtaW4ifQ.4WOgSreTndbexMIxBg2JeqhpKND0O9LEgEB5LnkdgWY'
    ```

  - **Responses**:
    - **200**: User deactivated successfully.
      - **Response body**:
        ```json
        {
          "message": "User Deactivated successfully",
          "code": 200,
          "data": null
        }
        ```

    - **401**: Unauthorized.
      - **Response body**:
        ```json
        {
          "message": "Invalid token",
          "code": 3300,
          "data": null
        }
        ```
    - **500**: Internal server.
      - **Response body**:
        ```json
        {
          "message": "Internal server error",
          "code": 5500,
          "data": null
        }
        ```
