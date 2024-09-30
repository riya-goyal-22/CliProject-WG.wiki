# Get All Users 

- **GET** `/admin/users`
  - **Description**: Get all users (for admin only).
  
  - **Request cURL**:
    ```bash
    curl --location 'http://localhost:8000/admin/users' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3Mjc1OTQ5NTIsImlkIjoiNTBjMjBjNzQtN2UyOS0xMWVmLTllNjQtOWNiNmQwYmFkY2ZhIiwic3ViIjoidGVzdFVzZXJVc2VybmFtZTEifQ.5r9nwf1kMflEC2gw9s0EIalx_05ICd9nJBWndKzayD4'
    ```

  - **Responses**:
    - **200**: Successfully retrieved users.
      - **Response body**:
        ```json
        {
          "message": "Success",
          "code": 200,
          "data": [
            {
              "id": "11e6b4a9-7830-11ef-94b7-9cb6d0badcfa",
              "username": "testUser",
              "city": "delhi",
              "living_since": 0,
              "tag": "newbie"
            }
          ]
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
