# Reactivate a User

- **POST** `/admin/reactivate/user/:user_id`
  - **Description**: Reactivate a user (for admin only).
  
  - **Path Variables**:
    - **user_id**: User Id
  
  - **Request cURL**:
    ```bash
    curl --location --request POST 'http://localhost:8000/admin/reactivate/user/1cbdeca3-7830-11ef-94b7-9cb6d0badcfa' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3Mjc2MDA5MjYsImlkIjoiMTFlNmI0YTktNzgzMC0xMWVmLTk0YjctOWNiNmQwYmFkY2ZhIiwic3ViIjoiYWRtaW4ifQ.oOMRNaIDd4pqLy8RrQtdGcmG2n-YKrk4MxrPh4n3gJ8'
    ```

  - **Responses**:
    - **200**: Successfully re-activated user.
      - **Response body**:
        ```json
        {
          "message": "User reactivated successfully",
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

    - **500**: Internal Server Error.
      - **Response body**:
        ```json
        {
          "message": "DB Error",
          "code": 5500,
          "data": null
        }
        ```

    - **404**: Not Found Error.
      - **Response body**:
        ```json
        {
          "message": "User not found",
          "code": 4400,
          "data": null
        }
        ```
