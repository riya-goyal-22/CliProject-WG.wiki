# Get All Questions 

- **GET** `/admin/questions`
  - **Description**: Get all questions (for admin only).
  
  - **Request cURL**:
    ```bash
    curl --location 'http://localhost:8000/admin/questions' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3Mjc2MDA5MjYsImlkIjoiMTFlNmI0YTktNzgzMC0xMWVmLTk0YjctOWNiNmQwYmFkY2ZhIiwic3ViIjoiYWRtaW4ifQ.oOMRNaIDd4pqLy8RrQtdGcmG2n-YKrk4MxrPh4n3gJ8'
    ```

  - **Responses**:
    - **200**: Successfully retrieved questions.
      - **Response body**:
        ```json
        {
          "message": "Success",
          "code": 200,
          "data": [
            {
              "question_id": "1Aiv",
              "post_id": "7X1p",
              "user_id": "a985d85d-7c99-11ef-9e64-9cb6d0badcfa",
              "text": "",
              "replies": [],
              "created_at": "2024-09-27 06:28:09"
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
