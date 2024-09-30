# Get All Posts

- **GET** `/api/posts/all`
  - **Description**: Authenticate a user and get all posts.
  
  - **Query Params**:
    - **filter**: food/travel/shopping/other
    - **limit**: number of posts

  - **Request cURL**:
    ```bash
    curl --location 'http://localhost:8000/api/posts/all?filter=other&limit=2' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3Mjc0MjA5OTcsImlkIjoiMTFlNmI0YTktNzgzMC0xMWVmLTk0YjctOWNiNmQwYmFkY2ZhIiwic3ViIjoiYWRtaW4ifQ.4WOgSreTndbexMIxBg2JeqhpKND0O9LEgEB5LnkdgWY'
    ```

  - **Responses**:
    - **200**: Successfully retrieved posts.
      - **Response body**:
        ```json
        {
          "message": "Success",
          "code": 200,
          "data": [
            {
              "post_id": "+4qQ",
              "user_id": "11e6b4a9-7830-11ef-94b7-9cb6d0badcfa",
              "title": "new post with uuid",
              "type": "other",
              "content": "new",
              "likes": 0,
              "created_at": "2024-09-24 00:53:19"
            },
            {
              "post_id": "7X1p",
              "user_id": "11e6b4a9-7830-11ef-94b7-9cb6d0badcfa",
              "title": "new post with uuid",
              "type": "other",
              "content": "new",
              "likes": 5,
              "created_at": "2024-09-27 05:07:57"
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
