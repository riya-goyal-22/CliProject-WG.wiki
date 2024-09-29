# User Profile
- **POST** `/api/users/profile`
  - **Description**: Authenticate a user and retrieve their profile.

  - **Request cURL**:
    ```bash
    curl --location 'http://localhost:8000/api/users/profile' \
      --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3Mjc0MTkxOTksImlkIjoiZTRmMTZmYzQtN2M5Mi0xMWVmLTllNjQtOWNiNmQwYmFkY2ZhIiwic3ViIjoidGVzdFVzZXJVc2VybmFtZTEifQ.eRcttjmWaV6vgWRc17d5l6eF5THr-Mv1VnF-8e1GR84'
    ```

  - **Responses**:
    - **200**: Profile retrieved successfully.
      - **Response body**:
        ```json
        {
          "id": "e4f16fc4-7c92-11ef-9e64-9cb6d0badcfa",
          "username": "testUserUsername1",
          "city": "delhi",
          "living_since": 1,
          "tag": "newbie"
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
