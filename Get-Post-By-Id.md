# Get Post By Id

- **GET** `/api/post/{post_id}`
  - **Description**: Authenticate a user and get a post by ID.
  
  - **Path Variables**:
    - **post_id**: Post ID 

  - **Request cURL**:
    ```bash
    curl --location 'http://localhost:8000/api/post/XXUJ' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3Mjc0MjA5OTcsImlkIjoiMTFlNmI0YTktNzgzMC0xMWVmLTk0YjctOWNiNmQwYmFkY2ZhIiwic3ViIjoiYWRtaW4ifQ.4WOgSreTndbexMIxBg2JeqhpKND0O9LEgEB5LnkdgWY'
    ```

  - **Responses**:
    - **200**: Successfully retrieved post.
      - **Response body**:
        ```json
        {
          "message": "Success",
          "code": 200,
          "data": {
            "post_id": "+4qQ",
            "uuid": "11e6b4a9-7830-11ef-94b7-9cb6d0badcfa",
            "title": "new post with uuid",
            "type": "other",
            "content": "new",
            "likes": 0,
            "created_at": "2024-09-24T00:53:19Z",
            "questions": [
              {
                "q_id": "ebPR",
                "question_text": "",
                "replies": []
              }
            ]
          }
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
