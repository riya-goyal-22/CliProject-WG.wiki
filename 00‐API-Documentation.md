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

 - [User Signup](https://github.com/riya-goyal-22/CliProject-WG/wiki/01%E2%80%90User-Signup)
   - **POST** `/signup`

 - [User Login](https://github.com/riya-goyal-22/CliProject-WG/wiki/02%E2%80%90User-Login)
   - **POST** `/login`
 
 - [User Deactivate](https://github.com/riya-goyal-22/CliProject-WG/wiki/05%E2%80%90User-Deactivate)
   - **POST** `/api/user/deactivate`

 - [View Profile](https://github.com/riya-goyal-22/CliProject-WG/wiki/03%E2%80%90User-Profile)
   - **GET** `/api/user/profile`

 - [View Notifications](https://github.com/riya-goyal-22/CliProject-WG/wiki/04%E2%80%90User-Notifications)
   - **GET** `/api/user/notification`

## Post Management

 - [Get all posts](https://github.com/riya-goyal-22/CliProject-WG/wiki/06%E2%80%90Get-all-posts)
   - **GET** `/api/posts/all`

 - [Create post](https://github.com/riya-goyal-22/CliProject-WG/wiki/09%E2%80%90Create-post)
   - **POST** `/api/post`

 - [Get post by Id](https://github.com/riya-goyal-22/CliProject-WG/wiki/08%E2%80%90Get-Post-By-Id)
   - **GET** `/api/post/{post_id}`

 - [Update post](https://github.com/riya-goyal-22/CliProject-WG/wiki/10%E2%80%90Edit-a-post)
   - **PUT** `/api/user/post/{post_id}`

 - [Delete post](https://github.com/riya-goyal-22/CliProject-WG/wiki/12%E2%80%90Delete-a-post)
   - **DELETE** `/api/user/post/{post_id}`

 - [Like post](https://github.com/riya-goyal-22/CliProject-WG/wiki/11%E2%80%90Like-a-post)
   - **POST** `/api/post/{post_id}/like`

 - [Get user posts](https://github.com/riya-goyal-22/CliProject-WG/wiki/07%E2%80%90Display-user's-post)
   - **GET** `/api/user/posts/all`
  
## Question Management

 - [Get all questions](https://github.com/riya-goyal-22/CliProject-WG/wiki/15%E2%80%90Get-all-questions-for-a-post)
   - **GET** `/api/post/{post_id}/questions/all`

 - [Add question](https://github.com/riya-goyal-22/CliProject-WG/wiki/13%E2%80%90Create-Question)
   - **POST** `/api/post/{post_id}/question`
   
 - [Add answer to question](https://github.com/riya-goyal-22/CliProject-WG/wiki/14%E2%80%90Add-Answer-to-question)
   - **PUT** `/api/post/{post_id}/question/{ques_id}`

 - [Delete Question](https://github.com/riya-goyal-22/CliProject-WG/wiki/16%E2%80%90Delete-question)
   - **DELETE** `/api/post/{post_id}/question/{ques_id}`

## Admin Endpoints

 - [Get all users](https://github.com/riya-goyal-22/CliProject-WG/wiki/18%E2%80%90Get-all-questions-(for-admin-only))
   - **GET** `/admin/users`

 - [Get all questions](https://github.com/riya-goyal-22/CliProject-WG/wiki/18%E2%80%90Get-all-questions-(for-admin-only))
   - **GET** `/admin/questions`

 - [Delete user](https://github.com/riya-goyal-22/CliProject-WG/wiki/19%E2%80%90Delete-a-user-(for-admin-only))
   - **DELETE** `/admin/user/{user_id}`

 - [Delete post](https://github.com/riya-goyal-22/CliProject-WG/wiki/20%E2%80%90Delete-a-post-(for-admin-only))
   - **DELETE** `/admin/post/{post_id}`

 - [Delete questions](https://github.com/riya-goyal-22/CliProject-WG/wiki/21%E2%80%90Delete-a-question-(for-admin-only))
   - **DELETE** `/admin/question/{ques_id}`

 - [Reactivate user](https://github.com/riya-goyal-22/CliProject-WG/wiki/22%E2%80%90Re%E2%80%90Activate-User-(for-admin-only))
   - **POST** `/admin/reactivate/user/{user_id}`

## Error Codes
 - **3300**: `Authorization Error`
 - **4400**: `Invalid Request`
 - **5500**: `DB Error`

## Conclusion
This API allows for efficient management of users, posts, and questions, providing all the necessary endpoints for common operations. Ensure that all requests and responses are formatted correctly as per the specifications outlined above.

For any questions or further clarifications, please refer to the API support team.
