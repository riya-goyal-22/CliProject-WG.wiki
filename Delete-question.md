# Delete question 

- **DELETE** `/api/post/:post_id/question/:ques_id`
  - **Description**: Authenticate a user and delete a question.
  
  - **Path Variables**:
    - **post_id**: Post ID
    - **ques_id**: Question ID
  
  - **Request cURL**:
    ```bash
    curl --location --request DELETE 'http://localhost:8000/api/post/XXUJ/question/p6y1' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3Mjc0MjA5OTcsImlkIjoiMTFlNmI0YTktNzgzMC0xMWVmLTk0YjctOWNiNmQwYmFkY2ZhIiwic3ViIjoiYWRtaW4ifQ.4WOgSreTndbexMIxBg2JeqhpKND0O9LEgEB5LnkdgWY'
    ```

  - **Responses**:
    - **200**: Successfully deleted question.
      - **Response body**:
        ```json
        {
          "message": "Question Deleted",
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
          "message": "Question id doesn't exist",
          "code": 4400,
          "data": null
        }
        ```
