# Local Eyes API Documentation

## Overview
The Local Eyes API is a RESTful API that allows interaction with review posts and the ability to add and answer questions related to those posts.

### Base URL
`http://localhost:8000`

### Tags
- **Users**: Operations related to user management.
- **Posts**: Operations related to managing posts.
- **Questions**: Operations related to questions associated with posts.
- **Admin**: Operations related to admin.

## API Endpoints

## User Management

 - **User Signup**[User SignUp](https://github.com/riya-goyal-22/CliProject-WG/wiki/01%E2%80%90User-Signup)
   - **POST** `/signup`

 - **User Login**
   - **POST** `/login`
 
 - **Deactivate User Account**
   - **POST** `/api/user/deactivate`

 - **View Profile**
   - **GET** `/api/user/profile`

 - **View Notifications**
   - **GET** `/api/user/notification`

## Post Management

 - **Get All Posts**
   - **GET** `/api/posts/all`

 - **Create Post**
   - **POST** `/api/post`

 - **Get Post by ID**
   - **GET** `/api/post/{post_id}`

 - **Update Post**
   - **PUT** `/api/user/post/{post_id}`

 - **Delete Post**
   - **DELETE** `/api/user/post/{post_id}`

 - **Like Post**
   - **POST** `/api/post/{post_id}/like`

 - **Get User Posts**
   - **GET** `/api/user/posts/all`
  
## Question Management

 - **Get All Questions for a Post**
   - **GET** `/api/post/{post_id}/questions/all`

 - **Add Question for Post**
   - **POST** `/api/post/{post_id}/question`
   
 - **Add Answer to Question**
   - **PUT** `/api/post/{post_id}/question/{ques_id}`

 - **Delete Question**
   - **DELETE** `/api/post/{post_id}/question/{ques_id}`

## Admin Endpoints

 - **Get All Users**
   - **GET** `/admin/users`

 - **Get All Questions**
   - **GET** `/admin/questions`

 - **Delete User**
   - **DELETE** `/admin/user/{user_id}`

 - **Delete Post**
   - **DELETE** `/admin/post/{post_id}`

 - **Delete Question**
   - **DELETE** `/admin/question/{ques_id}`

 - **Reactivate User**
   - **POST** `/admin/reactivate/user/{user_id}`

## Error Codes
 - **3300**: `Authorization Error`
 - **4400**: `Invalid Request`
 - **5500**: `DB Error`

## Conclusion
This API allows for efficient management of users, posts, and questions, providing all the necessary endpoints for common operations. Ensure that all requests and responses are formatted correctly as per the specifications outlined above.

For any questions or further clarifications, please refer to the API support team.
