# Get All Questions 

- **GET** `/api/post/:post_id/questions/all`
  - **Description**: Authenticate a user and retrieve all questions associated with a post.
  
  - **Path Variables**:
    - **post_id**: Post ID
  
  - **Request cURL**:
    ```bash
    curl --location 'http://localhost:8000/api/post/XXUJ/questions/all' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3Mjc0MjA5OTcsImlkIjoiMTFlNmI0YTktNzgzMC0xMWVmLTk0YjctOWNiNmQwYmFkY2ZhIiwic3ViIjoiYWRtaW4ifQ.4WOgSreTndbexMIxBg2JeqhpKND0O9LEgEB5LnkdgWY'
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
              "question_id": "ebPR",
              "post_id": "+4qQ",
              "user_id": "11e6b4a9-7830-11ef-94b7-9cb6d0badcfa",
              "text": "",
              "replies": [],
              "created_at": "2024-09-27 06:13:04"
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

    - **404**: Not Found Error.
      - **Response body**:
        ```json
        {
          "message": "Post id doesn't exist",
          "code": 4400,
          "data": null
        }
        ```
