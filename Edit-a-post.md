# Update Post 

- **PUT** `/api/user/post/:post_id`
  - **Description**: Authenticate a user and update a user's post.
  
  - **Path Variables**:
    - **post_id**: Post ID
  
  - **Request cURL**:
    ```bash
    curl --location --request PUT 'http://localhost:8000/api/user/post/v2Zr' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3Mjc0MjA5OTcsImlkIjoiMTFlNmI0YTktNzgzMC0xMWVmLTk0YjctOWNiNmQwYmFkY2ZhIiwic3ViIjoiYWRtaW4ifQ.4WOgSreTndbexMIxBg2JeqhpKND0O9LEgEB5LnkdgWY' \
    --data '{
        "title": "updated",
        "content": "updated content"
    }'
    ```

  - **Responses**:
    - **200**: Successfully updated post.
      - **Response body**:
        ```json
        {
          "message": "Post updated successfully",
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
          "message": "Post id doesn't exist",
          "code": 4400,
          "data": null
        }
        ```
