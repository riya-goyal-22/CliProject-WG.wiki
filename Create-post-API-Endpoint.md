# Create Post

- **POST** `/api/post`
  - **Description**: Authenticate a user and create a post.

  - **Request cURL**:
    ```bash
    curl --location 'http://localhost:8000/api/post' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3Mjc0MjA5OTcsImlkIjoiMTFlNmI0YTktNzgzMC0xMWVmLTk0YjctOWNiNmQwYmFkY2ZhIiwic3ViIjoiYWRtaW4ifQ.4WOgSreTndbexMIxBg2JeqhpKND0O9LEgEB5LnkdgWY' \
    --data '{
        "title": "new post",
        "content": "new",
        "type": "other"
    }'
    ```

  - **Responses**:
    - **201**: Successfully created post.
      - **Response body**:
        ```json
        {
          "message": "Post created successfully",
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
