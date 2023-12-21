## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors":[
            "Unauthorized"
        ]
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/auth
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "email": "john.smith@gmail.com",
        "activeWorkspaceId": 1,
    }
    ```

### Log In a User

Logs in a user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "activeWorkspaceId": 7,
        "email": "john.smith@gmail.com",
        "id": 1
    }
    ```

* Error Response: Invalid Credentials/Body Validation Errors  
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "email : Invalid email address.",
            "email : Email provided not found.",
            "password : Field must be between 6 and 16 characters long.",
            "password : Password was incorrect."
        ]
    }
    ```

### Log In as Demo User

Logs in as demo user without providing credentials and returns the demo user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/demo_login/:demo_user_id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "activeWorkspaceId": 7,
        "email": "john.smith@gmail.com",
        "id": 1
    }
    ```

* Error Response: Invalid Demo User ID  
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Demo user is not found"
        ]
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "email": "john.smith@gmail.com",
        "activeWorkspaceId": 1,
      }
    }
    ```

* Error response: User Exists/Body Validation Errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "activeWorkspaceId": 7,
        "email": "john.smith@gmail.com",
        "id": 1
    }
    ```

### Log Out a User

Logs out the current user

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/auth/logout
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "message": "User logged out"
    }
    ```

# WORKSPACE

## Get workspace Detail

Returns the information about a specific workspace 

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/workspaces/:workspace_id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "name": "Sample Workspace",
        "ownerId": 1
        "activeChannelId": 1,
        "iconUrl": "https://klack.com/icon.jpg",
        "createdAt": "Mon, 18 Dec 2023 02:00:34 GMT",
        "joinedAt": "Mon, 18 Dec 2023 02:00:34 GMT",
    }
    ```

* Error Response: Invalid WorkspaceId
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Workspace is not found"
        ]
    }
    ```

## Get Current User's Workspaces

Return the information about all the workspaces that the current user has joined

* Require Authentication: true
* Request
  * Method: GET
  * URL: `/api/workspaces/current`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "workspaces": [
            {
                "id": 1,
                "name": "Sample Workspace 1",
                "ownerId": 1,
                "activeChannelId": 1,
                "iconUrl": "https://klack.com/icon.jpg",
                "createdAt": "Mon, 18 Dec 2023 02:00:34 GMT",
                "joinedAt": "Mon, 18 Dec 2023 02:00:34 GMT"
            },
            {
                "id": 2,
                "name": "Sample Workspace 2",
                "ownerId": 2,
                "activeChannelId": 2,
                "iconUrl": "https://klack.com/icon.jpg",
                "createdAt": "Tue, 19 Dec 2023 02:00:34 GMT",
                "joinedAt": "Tue, 19 Dec 2023 02:00:34 GMT"
            }
        ]
    }
    ```

## Create a New Workspace

Create a new workspace and return workspace's information.

* Require Authentication: true
* Request
  * Method: POST
  * URL: `/api/workspaces/new`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "New Workspace",
      "icon_url": "https://klack.com/icon.jpg",
      "nickname": "Engineer",
      "profile_image_url": "https://klack.com/profile.jpg"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "workspace": {
            "id": 2,
            "name": "New Workspace",
            "ownerId": 1,
            "activeChannelId": 2,
            "iconUrl": "https://klack.com/icon.jpg",
            "createdAt": "Wed, 20 Dec 2023 02:00:34 GMT",
            "joinedAt": "Wed, 20 Dec 2023 02:00:34 GMT"
        },
        "workspaceUser": {
            "workspaceId": 2,
            "userId": 1,
            "nickname": "Engineer",
            "profileImageUrl": "https://klack.com/profile.jpg",
            "role": "admin",
            "activeChannelId": 2
        },
        "channel": {
            "id": 2,
            "name": "general",
            "description": "This is the one channel that will always include everyone. It's a great spot for announcements and team-wide conversations.",
            "creatorId": 1,
            "creatorEmail": "john.smith@gmail.com", 
            "workspaceId": 2,
            "createdAt": "Wed, 20 Dec 2023 02:00:34 GMT",
            "joinedAt": "Wed, 20 Dec 2023 02:00:34 GMT",
            "lastViewedAt": "Wed, 20 Dec 2023 02:00:34 GMT",
            "messageNum": 1,
            "users": [
                1
            ]
        },
        "message": {
            "id": 2,
            "senderId": 1,
            "senderEmail": "john.smith@gmail.com", 
            "channelId": 2,
            "workspaceId": 2,
            "content": "Joined",
            "systemMessage": true,
            "createdAt": "Wed, 20 Dec 2023 02:00:34 GMT",
            "updatedAt": "Wed, 20 Dec 2023 02:00:34 GMT",
            "attachments": []
            "replies": {}
        },
        "prevActiveChannel": {
            "id": 1,
            "name": "general",
            "description": "This is the one channel that will always include everyone. It's a great spot for announcements and team-wide conversations.",
            "creatorId": 1,
            "creatorEmail": "john.smith@gmail.com", 
            "workspaceId": 1,
            "createdAt": "Tue, 19 Dec 2023 02:00:34 GMT",
            "joinedAt": "Tue, 19 Dec 2023 02:00:34 GMT",
            "lastViewedAt": "Tue, 19 Dec 2023 02:00:34 GMT",
            "messageNum": 1,
            "users": [
                1
            ]
        }
    }
    ```

* Error Response: Body Validation Error
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "name: Field must be between 1 and 80 characters long.",
            "icon_url: Field cannot be longer than 255 characters.",
            "nickname: Field must be between 1 and 80 characters long.",
            "profile_image_url: Field cannot be longer than 255 characters."
        ]
    }
    ```
