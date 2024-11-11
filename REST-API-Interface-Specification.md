# REST API Interface Specification

## Table of Contents
1. [Introduction](#introduction)
2. [Response Codes](#response-codes)
3. [Authentication](#authentication)
    1. [POST /api/token](#post-apitoken)
    2. [POST /api/token/refresh](#post-apitokenrefresh)
    3. [POST /api/token/verify](#post-apitokenverify)
4. [Login/Logout](#loginlogout)
    1. [POST /api/login](#post-apilogin)
    2. [POST /api/logout](#post-apilogout)
5. [Endpoints](#endpoints)
    1. [Profile](#profile)
        1. [GET /api/profile/](#get-apiprofile)
        2. [POST /api/profile](#post-apiprofile)
        3. [PUT /api/profile/{id}](#put-apiprofileid)
        4. [DELETE /api/profile/{id}](#delete-apiprofileid)
    2. [Profile_Status](#profile_status)
        1. [GET /api/profile_status](#get-apiprofile_status)
        2. [POST /api/profile_status](#post-apiprofile_status)
    3. [Blog_Post](#blog_post)
        1. [GET /api/blog_post](#get-apiblog_post)
        2. [GET /api/blog_post/{id}](#get-apiblog_postid)
        3. [POST /api/blog_post](#post-apiblog_post)
        4. [PUT /api/blog_post/{id}](#put-apiblog_postid)
        5. [DELETE /api/blog_post/{id}](#delete-apiblog_postid)
    4. [Profile_Tracker](#profile_tracker)
        1. [GET /api/profile_tracker](#get-apiprofile_tracker)
        2. [POST /api/profile_tracker](#post-apiprofile_tracker)
        3. [PUT /api/profile_tracker/{id}](#put-apiprofile_trackerid)
    5. [Comment](#comment)
        1. [GET /api/comment](#get-apicomment)
        2. [GET /api/comment/{id}](#get-apicommentid)
        3. [POST /api/comment](#post-apicomment)
        4. [PUT /api/comment/{id}](#put-apicommentid)
        5. [DELETE /api/comment/{id}](#delete-apicommentid)
    6. [Blog_Post_Type](#blog_post_type)
        1. [GET /api/blog_post_type](#get-apiblog_post_type)
    7. [Notification](#notification)
        1. [GET /api/notification](#get-apinotification)
        2. [DELETE /api/notification/{id}](#delete-apinotificationid)
    8. [Group](#group)
        1. [GET /api/group](#get-apigroup)
        2. [GET /api/group/{id}](#get-apigroupid)
        3. [POST /api/group](#post-apigroup)
        4. [PUT /api/group/{id}](#put-apigroupid)
        5. [DELETE /api/group/{id}](#delete-apigroupid)
    9. [Group_Profile](#group_profile)
        1. [GET /api/group_profile](#get-apigroup_profile)
        2. [GET /api/group_profile/{id}](#get-apigroup_profileid)
        3. [POST /api/group_profile](#post-apigroup_profile)
        4. [PUT /api/group_profile/{id}](#put-apigroup_profileid)
        5. [DELETE /api/group_profile/{id}](#delete-apigroup_profileid)

## Introduction
This Document describes our REST API Interface Specification of Hopeful Horizons.

## Response Codes

### 200 OK
- **Description**: The request has succeeded.
- **Example**:
    ```json
    {
        "message": "Request was successful"
    }
    ```

### 201 Created
- **Description**: The request has succeeded and a new resource has been created as a result.
- **Example**:
    ```json
    {
        "message": "Resource created successfully"
    }
    ```

### 202 Accepted
- **Description**: The request has been accepted for processing, but the processing has not been completed.
- **Example**:
    ```json
    {
        "message": "Request accepted for processing"
    }
    ```


### 204 No Content
- **Description**: The server successfully processed the request, but is not returning any content.
- **Example**:
    ```json
    {
        "message": "No content to return"
    }
    ```

### 400 Bad Request
- **Description**: The server could not understand the request due to invalid syntax.
- **Example**:
    ```json
    {
        "error": "Invalid request parameters"
    }
    ```

### 401 Unauthorized
- **Description**: The client must authenticate itself to get the requested response.
- **Example**:
    ```json
    {
        "error": "Authentication credentials were not provided"
    }
    ```

### 403 Forbidden
- **Description**: The client does not have access rights to the content.
- **Example**:
    ```json
    {
        "error": "You do not have permission to perform this action"
    }
    ```

### 404 Not Found
- **Description**: The server can not find the requested resource.
- **Example**:
    ```json
    {
        "error": "The requested resource was not found"
    }
    ```

## Authentication
We use the Django JWT authentication mechanism. To authenticate, you need to obtain a token by providing your credentials to the `/api/token/` endpoint. This token must be included in the `Authorization` header of your requests to access protected endpoints.

### Authentication Endpoints

#### POST /api/token/
- **Description**: Obtain a JWT token by providing user credentials.
- **Request Body**:
    ```json
    {
        "username": "your_username",
        "password": "your_password"
    }
    ```

- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "access": "your_access_token",
        "refresh": "your_refresh_token"
    }
    ```

#### POST /api/token/refresh/
- **Description**: Refresh an expired JWT token using the refresh token.
- **Request Body**:
    ```json
    {
        "refresh": "your_refresh_token"
    }
    ```
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "access": "your_new_access_token"
    }
    ```

#### POST /api/token/verify/
- **Description**: Verify the validity of a JWT token.
- **Request Body**:
    ```json
    {
        "token": "your_access_token"
    }
    ```
- **Response**:
    - **Status Code**: 200 OK

## Login/Logout

### Login

#### POST /api/login/
- **Description**: Log in a user by providing credentials.
- **Request Body**:
    ```json
    {
        "username": "your_username",
        "password": "your_password"
    }
    ```
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "access": "your_access_token",
        "refresh": "your_refresh_token"
    }
    ```

### Logout

#### POST /api/logout/
- **Description**: Log out a user by invalidating the refresh token.
- **Request Body**:
    ```json
    {
        "refresh": "your_refresh_token"
    }
    ```
- **Response**:
    - **Status Code**: 204 No Content


## Endpoints
TODO define all error codes for the enpoints

### Profile

#### GET /api/profile
- **Description**: Retrieve a list of all profiles.
- **Path Parameters**:
    - `search` (string)[optional] - Search value for the username.
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "profiles": [
            {
                "profile_id": number,
                "username": string,
            }
        ]
    }
    ```
    - **Possible Error Codes**
        - 401

#### GET /api/profile/{username}
- **Description**: Retrieve the logged in user profile.
- **Path Parameters**:
    - `username` (string) - Username of the logged in user.
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "profile_id": number,
        "username": string,
        "email:" string,
        "birthdate": string
    }
    ```
    - **Possible Error Codes**
        - 400, 401, 403

#### POST /api/profile
- **Description**: Create a new profile.
- **Request Body**:
    ```json
    {
        "username": string,
        "password" string,
        "email:" string,
        "birthdate": string
    }
    ```
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "profile_id": number,
        "username": string,
        "email:" string,
        "birthdate": string
    }
    ```
    - **Possible Error Codes**
        - 400

#### PUT /api/profile/{id}
- **Description**: Update an existing profile by ID.
- **Path Parameters**:
    - `id` (number) - ID of profile.
- **Request Body**:
    ```json
    {
        "username": string,
        "password" string,
        "email:" string,
        "birthdate": string
    }
    ```
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "profile_id": number,
        "username": string,
        "email:" string,
        "birthdate": string
    }
    ```
    - **Possible Error Codes**
        - 400, 401, 403

#### DELETE /api/profile/{id}
- **Description**: Disable a profile by ID.
- **Path Parameters**:
    - `id` (number) - ID of profile.
- **Response**:
    - **Status Code**: 204 No Content
    - **Possible Error Codes**
        - 400, 401, 403


### Profile_Status

#### GET /api/profile_status
- **Description**: Retrieve a list of profile statuses for the logged in user.
- **Request Parameters**:
    - `from` (string) - Start Date 
    - `to` (string)[optional] - End Date
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "profile_statuses": [
            {
                "status_id": number,
                "date": string,
                "mood": null | number,
                "energy_level": null | number,
                "sleep_quality": null | number,
                "anxiety_level": null | number,
                "appetite": null | number,
                "content": null | string
            }
        ]
    }
    ```
    - **Possible Error Codes**
        - 400, 401, 403

#### POST /api/profile_status
- **Description**: Create a new profile status for the logged in user.
- **Request Body**:
    ```json
    {
        "date": string,
        "mood": null | number,
        "energy_level": null | number,
        "sleep_quality": null | number,
        "anxiety_level": null | number,
        "appetite": null | number,
        "content": null | string
    }
    ```
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "profile_status_id": number,
        "date": string,
        "mood": null | number,
        "energy_level": null | number,
        "sleep_quality": null | number,
        "anxiety_level": null | number,
        "appetite": null | number,
        "content": null | string
    }
    ```
    - **Possible Error Codes**
        - 400, 401

### Blog_Post

#### GET /api/blog_post
- **Description**: Retrieve a list of blog posts. When the role of the logged in User is Therapist, then the list is ordered by date ascending. Othervise the list is ordered by date descending.
- **Request Parameters**:
    - `search` (string)[optional] - Search value for title.
    - `type` (int)[optional] - Type of the blog posts.
    - `owned` (boolean) - Indicator if the blog posts are from the logged in user or not. True = YES, FALSE = NO
    - `workspace` (boolean)[optional] - Indicator if the list should be the workspace for a therapist. Only commented blog posts are returned.
    - `group_name` (string)[optional] - If the selected type is `group` then a group name can be defined.
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "blog_posts": [
            {
                "blog_post_id": number,
                "date": string,
                "title": string,
                "content": string,
                "type": number
            }
        ]
    }
    ```
    - **Possible Error Codes**
        - 400, 401, 403

#### GET /api/blog_post/{id}
- **Description**: Retrieve a specific blog post by ID.
- **Path Parameters**:
    - `id` (number) - ID of the blog post.
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "blog_post_id": number,
        "date": string,
        "title": string,
        "content": string,
        "type": number
    }
    ```
    - **Possible Error Codes**
        - 400, 401, 403

#### POST /api/blog_post
- **Description**: Create a new blog post for the logged in user.
- **Request Body**:
    ```json
    {
        "title": string,
        "content": string,
        "type": number
    }
    ```
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "blog_post_id": number,
        "date": string,
        "title": string,
        "content": string,
        "type": number
    }
    ```
    - **Possible Error Codes**
        - 400, 401

#### PUT /api/blog_post/{id}
- **Description**: Update an existing blog post by ID.
- **Path Parameters**:
    - `id` (number) - ID of the blog post.
- **Request Body**:
    ```json
    {
        "title": string,
        "content": string,
        "type": number
    }
    ```
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "blog_post_id": number,
        "date": string,
        "title": string,
        "content": string,
        "type": number
    }
    ```
    - **Possible Error Codes**
        - 400, 401, 403

#### DELETE /api/blog_post/{id}
- **Description**: Delete a blog post by ID.
- **Path Parameters**:
    - `id` (number) - ID of the blog post.
- **Response**:
    - **Status Code**: 204 No Content
    - **Possible Error Codes**
        - 400, 401, 403

### Profile_Tracker

#### GET /api/profile_tracker
- **Description**: Retrieve the profile tracker of the logged in user.
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "tracker_id": number,
        "is_enabled": boolean,
        "track_mood": boolean,
        "track_energy_level": boolean,
        "track_sleep_quality": boolean,
        "track_anxiety_level": boolean,
        "track_appetite": boolean,
        "track_content": boolean
    }
    ```
    - **Possible Error Codes**
        - 401

#### POST /api/profile_tracker
- **Description**: Create a new profile tracker.
- **Request Body**:
    ```json
    {
        "is_enabled": boolean,
        "track_mood": boolean,
        "track_energy_level": boolean,
        "track_sleep_quality": boolean,
        "track_anxiety_level": boolean,
        "track_appetite": boolean,
        "track_content": boolean
    }
    ```
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "tracker_id": number,
        "is_enabled": boolean,
        "track_mood": boolean,
        "track_energy_level": boolean,
        "track_sleep_quality": boolean,
        "track_anxiety_level": boolean,
        "track_appetite": boolean,
        "track_content": boolean
    }
    ```
    - **Possible Error Codes**
        - 400, 401

#### PUT /api/profile_tracker/{id}
- **Description**: Update an existing profile tracker by ID.
- **Path Parameters**:
    - `id` (number) - ID of the profile tracker.
- **Request Body**:
    ```json
    {
        "is_enabled": boolean,
        "track_mood": boolean,
        "track_energy_level": boolean,
        "track_sleep_quality": boolean,
        "track_anxiety_level": boolean,
        "track_appetite": boolean,
        "track_content": boolean
    }
    ```
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "tracker_id": number,
        "is_enabled": boolean,
        "track_mood": boolean,
        "track_energy_level": boolean,
        "track_sleep_quality": boolean,
        "track_anxiety_level": boolean,
        "track_appetite": boolean,
        "track_content": boolean
    }
    ```
    - **Possible Error Codes**
        - 400, 401, 403

### Comment

#### GET /api/comment
- **Description**: Retrieve a list of comments for a specific blog post. 
Returns first 10 newest comments if page is 0, else the page increases the offset by page*10.
- **Request Parameters**:
    - `blog` (number) - ID of the blog post.
    - `page` (number) - Page number.
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "comments": [
            {
                "comment_id": number,
                "date": string,
                "content": string,
                "username": string,
                "blog_post_id": number
            }
        ]
    }
    ```
    - **Possible Error Codes**
        - 400, 401, 403

#### GET /api/comment/{id}
- **Description**: Retrieve a specific comment by ID.
- **Path Parameters**:
    - `id` (number) - ID of the comment.
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "comment_id": number,
        "date": string,
        "content": string,
        "username": string,
        "blog_post_id": number
    }
    ```
    - **Possible Error Codes**
        - 400, 401, 403

#### POST /api/comment
- **Description**: Create a new comment. This creates a new notification of the blog post owner as well.
- **Request Body**:
    ```json
    {
        "blog_post_id": number,
        "content": string,
    }
    ```
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "comment_id": number,
        "date": string,
        "content": string,
        "username": string
    }
    ```
    - **Possible Error Codes**
        - 400, 401, 403

#### PUT /api/comment/{id}
- **Description**: Update an existing comment by ID.
- **Path Parameters**:
    - `id` (number) - ID of the comment.
- **Request Body**:
    ```json
    {
        "content": string,
    }
    ```
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "comment_id": number,
        "date": string,
        "content": string,
        "username": string
    }
    ```
    - **Possible Error Codes**
        - 400, 401, 403

#### DELETE /api/comment/{id}
- **Description**: Delete a comment by ID.
- **Path Parameters**:
    - `id` (number) - ID of the comment.
- **Response**:
    - **Status Code**: 204 No Content
    - **Possible Error Codes**
        - 400, 401, 403

### Blog_Post_Type

#### GET /api/blog_post_type
- **Description**: Retrieve a list of all blog post types.
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "blog_post_types": [
            {
                "blog_post_type_id": number,
                "name": string
            }
        ]
    }
    ```
    - **Possible Error Codes**
        - 401

### Notification

#### GET /api/notification
- **Description**: Retrieve a list of open notifications for the logged in user.
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "notifications": [
            {
                "notification_id": number,
                "is_read": boolean,
                "comment_id": null | number,
                "group_id": null | number
            }
        ]
    }
    ```
    - **Possible Error Codes**
        - 401

#### DELETE /api/notification/{id}
- **Description**: Sets the notification state as read.
- **Path Parameters**:
    - `id` (number) - ID of the notification.
- **Response**:
    - **Status Code**: 204 No Content
    - **Possible Error Codes**
        - 400, 401, 403

### Group

#### GET /api/group
- **Description**: Retrieve a list of groups owned and/or joined by the logged in user.
- **Request Parameters**:
    - `owned` (boolean)[optional] - Indicator if the groups are owned by the logged in user.
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "groups": [
            {
                "group_id": number,
                "name": string,
                "description": string
            }
        ]
    }
    ```
    - **Possible Error Codes**
        - 401

#### GET /api/group/{id}
- **Description**: Retrieve a specific group by ID.
- **Path Parameters**:
    - `id` (number) - ID of the group.
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "group_id": number,
        "name": string,
        "description": string
    }
    ```
    - **Possible Error Codes**
        - 400, 401, 403

#### POST /api/group
- **Description**: Create a new group.
- **Request Body**:
    ```json
    {
        "name": string,
        "description": string,
    }
    ```
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "group_id": number,
        "name": string,
        "description": string
    }
    ```
    - **Possible Error Codes**
        - 400, 401

#### PUT /api/group/{id}
- **Description**: Update an existing group by ID.
- **Path Parameters**:
    - `id` (type) - Description
- **Request Body**:
    ```json
    {
        "name": string,
        "description": string
    }
    ```
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "group_id": number,
        "name": string,
        "description": string
    }
    ```
    - **Possible Error Codes**
        - 400, 401, 403

#### DELETE /api/group/{id}
- **Description**: Disables the group.
- **Path Parameters**:
    - `id` (number) - ID of the group.
- **Response**:
    - **Status Code**: 204 No Content
    - **Possible Error Codes**
        - 400, 401, 403

### Group Profile
TODO: Define POST/PUT/DELETE enpoints

#### GET /api/group_profile
- **Description**: Retrieve a list of all active and non owner profiles in a specfic group.
- **Request Parameters**:
    - `group_id` (number) - ID of the group.
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "group_profiles": [
            {
                "profile_id": number,
                "username": string
            }
        ]
    }
    ```

#### POST /api/group_profile
- **Description**: Create a new group profile. This creates a group notification for the receiving user.
- **Request Body**:
    ```json
    {
        "group_id": number,
        "profiles": [
            "profile_id": number
        ]
    }
    ```

#### PUT /api/group_profile/{id}
- **Description**: Update an existing group profile by ID.
- **Path Parameters**:
    - `id` (type) - Description
- **Request Body**:
    ```json
    {
        "key1": "new_value1",
        "key2": "new_value2"
    }
    ```
- **Response**:
    - **Status Code**: 200 OK
    - **Body**:
    ```json
    {
        "id": "resource_id",
        "key1": "new_value1",
        "key2": "new_value2"
    }
    ```

#### DELETE /api/group_profile/{id}
- **Description**: Disable a group profile by ID.
- **Path Parameters**:
    - `id` (number) - ID of the group profile.
- **Response**:
    - **Status Code**: 204 No Content