# Local Eyes API Documentation

## Overview
The Local Eyes API is a RESTful API that allows interaction with review posts, and the ability to add and answer questions related to those posts.

### Base URL
http:localhost:8000


### Tags
- **Users**: Operations related to user management.
- **Posts**: Operations related to managing posts.
- **Questions**: Operations related to questions associated with posts.

## API Endpoints

### User Management

#### User Signup
- **POST** `/users/signup`
  - **Description**: Create a new user account.
  - **Request Body**:
    ```json
    {
      "username": "string",
      "password": "string",
      "city": "string",
      "livingSince": {
        "days": int,
        "months": int,
        "years": int,
      }
    }
    ```

  - **Responses**:
    - `201`: User created successfully.
    - `400`: Bad Request.

#### User Login
- **POST** `/users/login`
  - **Description**: Authenticate a user and log them in.
  - **Request Body**:
    ```json
    {
      "username": "string",
      "password": "string"
    }
    ```
  - **Responses**:
    - `200`: Login Successful.
    - `401`: Unauthorized.

#### Get User Details
- **GET** `/user/{id}`
  - **Description**: Retrieve details of a specific user.
  - **Parameters**:
    - `id` (integer): ID of the user.
  - **Responses**:
    - `200`: User details in response body.
    - `400`: Bad Request.
    - `404`: User Not Found.

#### Deactivate User Account
- **PATCH** `/user/{id}`
  - **Description**: Deactivate a user account.
  - **Parameters**:
    - `id` (integer): ID of the user.
  - **Responses**:
    - `200`: User Deactivated.
    - `400`: Bad Request.
    - `404`: User Not Found.

---

### Post Management

#### Get All Posts
- **GET** `/posts`
  - **Description**: Retrieve all posts with optional filtering.
  - **Parameters**:
    - `filter` (string): Optional query parameter for filtering posts.
  - **Responses**:
    - `200`: Posts retrieved successfully.
    - `400`: Bad Request.

#### Create Post
- **POST** `/post`
  - **Description**: Create a new post.
  - **Request Body**:
    ```json
    {
      "title": "string",
      "content": "string",
      "type": "string (food|travel|shopping|other)"
    }
    ```
  - **Responses**:
    - `201`: Post Created.
    - `400`: Bad Request.

#### Get Post by ID
- **GET** `/post/{id}`
  - **Description**: Retrieve details of a specific post.
  - **Parameters**:
    - `id` (integer): ID of the post.
  - **Responses**:
    - `200`: Post details in response body.
    - `400`: Bad Request.
    - `404`: Post Not Found.

#### Update Post
- **PUT** `/post/{id}`
  - **Description**: Update an existing post.
  - **Parameters**:
    - `id` (integer): ID of the post.
  - **Request Body**:
    ```json
    {
      "title": "string",
      "content": "string",
      "type": "string (food|travel|shopping|other)"
    }
    ```
  - **Responses**:
    - `200`: Post updated successfully.
    - `400`: Bad Request.
    - `404`: Post Not Found.

#### Delete Post
- **DELETE** `/post/{id}`
  - **Description**: Delete a specific post.
  - **Parameters**:
    - `id` (integer): ID of the post.
  - **Responses**:
    - `204`: Post deleted successfully.
    - `404`: Post Not Found.

---

### Question Management

#### Get All Questions for a Post
- **GET** `/post/{post_id}/questions`
  - **Description**: Retrieve all questions related to a specific post.
  - **Parameters**:
    - `post_id` (integer): ID of the post.
  - **Responses**:
    - `200`: Questions retrieved successfully.
    - `400`: Bad Request.

#### Add Question for Post
- **POST** `/post/{post_id}/questions`
  - **Description**: Add a question to a specific post.
  - **Parameters**:
    - `post_id` (integer): ID of the post.
  - **Request Body**:
    ```json
    {
      "text": "string"
    }
    ```
  - **Responses**:
    - `201`: Question added successfully.
    - `400`: Bad Request.

#### Get Question by ID for Post
- **GET** `/post/{post_id}/question/{question_id}`
  - **Description**: Retrieve a specific question for a post.
  - **Parameters**:
    - `post_id` (integer): ID of the post.
    - `question_id` (integer): ID of the question.
  - **Responses**:
    - `200`: Question details in response body.
    - `400`: Bad Request.

#### Add Answer to Question
- **PATCH** `/post/{post_id}/question/{question_id}`
  - **Description**: Add an answer to a specific question.
  - **Parameters**:
    - `postId` (integer): ID of the post.
    - `questionId` (integer): ID of the question.
  - **Request Body**:
    ```json
    {
      "reply": "string"
    }
    ```
  - **Responses**:
    - `200`: Question updated successfully.
    - `404`: Question not found.

#### Delete Question
- **DELETE** `/post/{post_id}/question/{question_id}`
  - **Description**: Delete a specific question.
  - **Parameters**:
    - `postId` (integer): ID of the post.
    - `questionId` (integer): ID of the question.
  - **Responses**:
    - `204`: Question deleted successfully.
    - `404`: Question not found.

---

## Conclusion
This API allows for efficient management of users, posts, and questions, providing all the necessary endpoints for common operations. Ensure that all requests and responses are formatted correctly as per the specifications outlined above.

For any questions or further clarifications, please refer to the API support team.

