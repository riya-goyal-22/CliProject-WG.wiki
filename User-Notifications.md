# User Notifications

- **GET** `/api/user/notifications`
  - **Description**: Authenticate a user and retrieve their notifications.

  - **Request cURL**:
    ```bash
    curl --location 'http://localhost:8000/api/user/notification' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3Mjc0MTkxOTksImlkIjoiZTRmMTZmYzQtN2M5Mi0xMWVmLTllNjQtOWNiNmQwYmFkY2ZhIiwic3ViIjoidGVzdFVzZXJVc2VybmFtZTEifQ.eRcttjmWaV6vgWRc17d5l6eF5THr-Mv1VnF-8e1GR84'
    ```

  - **Responses**:
    - **200**: Profile retrieved successfully.
      - **Response body**:
        ```json
        {
          "message": "Success",
          "code": 200,
          "data": []
        }
        ```

    - **401**: Unauthorized.
      - **Response body**:
        ```json
        {
          "message": "Invalid token",
          "code": 401,
          "data": null
        }
        ```
