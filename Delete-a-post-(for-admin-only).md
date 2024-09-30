# Delete a Post

- **DELETE** `/admin/post/:post_id`
  - **Description**: Delete a post (for admin only).
  
  - **Path Variables**:
    - **post_id**: Post Id
  
  - **Request cURL**:
    ```bash
    curl --location --request DELETE 'http://localhost:8000/admin/post/XXUJ' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3Mjc2MDA5MjYsImlkIjoiMTFlNmI0YTktNzgzMC0xMWVmLTk0YjctOWNiNmQwYmFkY2ZhIiwic3ViIjoiYWRtaW4ifQ.oOMRNaIDd4pqLy8RrQtdGcmG2n-YKrk4MxrPh4n3gJ8'
    ```

  - **Responses**:
    - **200**: Successfully deleted post.
      - **Response body**:
        ```json
        {
          "message": "Post deleted successfully",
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
          "message": "Post not found",
          "code": 4400,
          "data": null
        }
        ```
