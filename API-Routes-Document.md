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
  * URL: `/api/auth`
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
        "activeWorkspaceId": 1
    }
    ```

### Log in a User

Logs in a user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: `/api/auth/login`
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
        "id": 1,
        "email": "john.smith@gmail.com",
        "activeWorkspaceId": 1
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

### Log in as Demo User

Logs in as demo user without providing credentials and returns the demo user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: `/api/auth/demo_login/:demo_user_id`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "email": "john.smith@gmail.com",
        "activeWorkspaceId": 1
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

### Sign up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: `/api/auth/signup`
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
        "id": 1,
        "email": "john.smith@gmail.com",
        "activeWorkspaceId": 1
    }
    ```

### Log out a User

Logs out the current user

* Require Authentication: false
* Request
  * Method: GET
  * URL: `/api/auth/logout`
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

## WORKSPACE

### Get Workspace Detail

Returns the information about a specific workspace 

* Require Authentication: true
* Request
  * Method: GET
  * URL: `/api/workspaces/:workspace_id`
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

* Error Response: Workspace Not Found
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

### Get Current User's Workspaces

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

### Create a New Workspace

Create a new workspace and a general channel in the workspace, join both the workspace and channel, and return workspace's and channel's information.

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
            "email": "john.smith@gmail.com",
            "profileImageUrl": "https://klack.com/profile.jpg",
            "role": "admin"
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
            "name: Field cannot be longer than 80 characters.",
            "icon_url: Field cannot be longer than 255 characters.",
            "nickname: Field cannot be longer than 80 characters.",
            "profile_image_url: Field cannot be longer than 255 characters."
        ]
    }
    ```

### Edit Workspace

Edit a workspace and return the workspace's information.

* Require Authentication: true
* Require Proper Authorization: User must be the admin of the workspace and set the workspace as the active workspace
* Request
  * Method: PUT
  * URL: `/api/workspaces/:workspace_id`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Edited Workspace",
      "icon_url": "https://klack.com/edited_icon.jpg"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "name": "Edited Workspace",
        "ownerId": 1,
        "activeChannelId": 1,
        "iconUrl": "https://klack.com/edited_icon.jpg",
        "createdAt": "Mon, 18 Dec 2023 02:00:34 GMT",
        "joinedAt": "Mon, 18 Dec 2023 02:00:34 GMT",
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
            "name: Field cannot be longer than 80 characters.",
            "icon_url: Field cannot be longer than 255 characters."
        ]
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
            "name: Field cannot be longer than 80 characters.",
            "icon_url: Field cannot be longer than 255 characters."
        ]
    }
    ```

* Error Response: User Not in Workspace
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not in the workspace"
        ]
    }
    ```

* Error Response: User Not Authorized to Edit Workspace
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not authorized to edit workspace"
        ]
    }
    ```

* Error Response: User Not Set Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must set the workspace as an active workspace before editing workspace"
        ]
    }
    ```

### Edit User Profile

Edit the user profile in the workspace and return the user's profile.

* Require Authentication: true
* Require Proper Authorization: User must be in the workspace and set the workspace as the active workspace
* Request
  * Method: PUT
  * URL: `/api/workspaces/:workspace_id/users/:user_id`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "nickname": "Manager",
      "profile_image_url": "https://klack.com/edited_profile.jpg"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "workspaceId": 1,
        "userId": 1,
        "nickname": "Manager",
        "email": "john.smith@gmail.com",
        "profileImageUrl": "https://klack.com/edited_profile.jpg",
        "role": "admin"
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
            "nickname: Field cannot be longer than 80 characters.",
            "profile_image_url: Field cannot be longer than 255 characters."
        ]
    }
    ```

* Error Response: User Not in workspace
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not in the workspace"
        ]
    }
    ```

* Error Response: User Not Authorized to Edit Profile
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is only authorized to edit their own profiles"
        ]
    }
    ```

* Error Response: User Not Set Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must set the workspace as an active workspace before editing profile"
        ]
    }
    ```

### Join Workspace

Join the workspace and the general channel in the workspace, and return workspace's and channel's information

* Require Authentication: true
* Require Proper Authorization: User must have a pending invitation for the workspace and not currently in the workspace
* Request
  * Method: PUT
  * URL: `/api/workspaces/:workspace_id/join?size=`
  * Query Parameters:
    * size: integer, minimum: 1, default: 50
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "nickname": "Accountant",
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
            "id": 1,
            "name": "Sample Workspace",
            "ownerId": 1,
            "activeChannelId": 1,
            "iconUrl": "https://klack.com/icon.jpg",
            "createdAt": "Wed, 20 Dec 2023 02:00:34 GMT",
            "joinedAt": "Wed, 21 Dec 2023 02:00:34 GMT"
        },
        "workspaceUsers": [
            {
                "workspaceId": 1,
                "userId": 1,
                "nickname": "Manager",
                "email": "john.smith@gmail.com"
                "profileImageUrl": "https://klack.com/profile.jpg",
                "role": "admin"
            }, 
            {
                "workspaceId": 1,
                "userId": 2,
                "nickname": "Accountant",
                "email": "daniel.smith@gmail.com"
                "profileImageUrl": "https://klack.com/profile.jpg",
                "role": "guest"
            }
        ],
        "channel": {
            "id": 1,
            "name": "general",
            "description": "This is the one channel that will always include everyone. It's a great spot for announcements and team-wide conversations.",
            "creatorId": 1,
            "creatorEmail": "john.smith@gmail.com", 
            "workspaceId": 1,
            "createdAt": "Wed, 20 Dec 2023 02:00:34 GMT",
            "joinedAt": "Wed, 21 Dec 2023 02:00:34 GMT",
            "lastViewedAt": "Wed, 21 Dec 2023 02:00:34 GMT",
            "messageNum": 2,
            "users": [
                1,
                2
            ]
        },
        "messages": [
            {
                "id": 3,
                "senderId": 2,
                "senderEmail": "daniel.smith@gmail.com", 
                "channelId": 1,
                "workspaceId": 1,
                "content": "Joined",
                "systemMessage": true,
                "createdAt": "Wed, 21 Dec 2023 02:00:34 GMT",
                "updatedAt": "Wed, 21 Dec 2023 02:00:34 GMT",
                "attachments": [],
                "replies": {}
            },
            {
                "id": 1,
                "senderId": 1,
                "senderEmail": "john.smith@gmail.com", 
                "channelId": 1,
                "workspaceId": 1,
                "content": "Joined",
                "systemMessage": true,
                "createdAt": "Wed, 20 Dec 2023 02:00:34 GMT",
                "updatedAt": "Wed, 20 Dec 2023 02:00:34 GMT",
                "attachments": [],
                "replies": {}
            }
        ],
        "messageSize": 50,
        "prevActiveChannel": {
            "id": 2,
            "name": "general",
            "description": "This is the one channel that will always include everyone. It's a great spot for announcements and team-wide conversations.",
            "creatorId": 1,
            "creatorEmail": "daniel.smith@gmail.com", 
            "workspaceId": 2,
            "createdAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "joinedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "lastViewedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "messageNum": 1,
            "users": [
                2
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
            "nickname: Field cannot be longer than 80 characters.",
            "profile_image_url: Field cannot be longer than 255 characters."
        ]
    }
    ```

* Error Response: Workspace Not Found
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

* Error Response: User Already in Workspace
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is already in the workspace"
        ]
    }
    ```

* Error Response: No Pending Invitation
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not authorized to join the workspace without a pending invitation"
        ]
    }
    ```

### Leave Workspace

Leave the workspace and all the channels that the current user has joined in the workspace.

* Require Authentication: true
* Require Proper Authorization: User must be in the workspace, not the owner of the workspace, and set the workspace as active workspace
* Request
  * Method: PUT
  * URL: `/api/workspaces/:workspace_id/leave`
  * Body: none

* Successful Response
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

* Error Response: Workspace Not Found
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

* Error Response: User Not in Workspace
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not in the workspace"
        ]
    }
    ```

* Error Response: User Not Authorized to Leave Workspace
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not authorized to leave the workspace as the workspace owner"
        ]
    }
    ```

* Error Response: User Not Set Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must set the workspace as active workspace before leaving workspace"
        ]
    }
    ```

### Delete Workspace

Delete the workspace 

* Require Authentication: true
* Require Proper Authorization: User must be the admin of the workspace and set the workspace as the active workspace
* Request
  * Method: DELETE
  * URL: `/api/workspaces/:workspace_id`
  * Body: none

* Successful Response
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

* Error Response: User Not in Workspace
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not in the workspace"
        ]
    }
    ```

* Error Response: User Not Authorized to Delete Workspace
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not authorized to delete the workspace"
        ]
    }
    ```

* Error Response: User Not Set Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must set the workspace as active workspace before deleting workspace"
        ]
    }
    ```

### Edit Workspace Active Channel

Edit the active channel of the workspace and return workspace's information

* Require Authentication: true
* Require Proper Authorization: User must be the in the workspace and channel, and set the workspace as the active workspace
* Request
  * Method: PUT
  * URL: `/api/workspaces/:workspace_id/active_channel`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "active_channel_id": 1,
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
            "id": 1,
            "name": "Sample Workspace",
            "ownerId": 1,
            "activeChannelId": 1,
            "iconUrl": "https://klack.com/icon.jpg",
            "createdAt": "Wed, 20 Dec 2023 02:00:34 GMT",
            "joinedAt": "Wed, 20 Dec 2023 02:00:34 GMT"
        },
        "prevActiveChannel": {
            "id": 2,
            "name": "product",
            "description": "This is the channel for product team",
            "creatorId": 1,
            "creatorEmail": "john.smith@gmail.com", 
            "workspaceId": 1,
            "createdAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "joinedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "lastViewedAt": "Wed, 20 Dec 2023 07:00:34 GMT",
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
            "active_channel_id: Channel is not found"
        ]
    }
    ```

* Error Response: User Not in Workspace
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not in the workspace"
        ]
    }
    ```

* Error Response: User Not Set Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Users must set the workspace as active workspace before updating active channel"
        ]
    }
    ```

* Error Response: User Not in Channel/Channel Not in Workspace
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not in the channel or channel is not in the workspace"
        ]
    }
    ```

## USER

### Get Associated Users

Return the profiles of all the users that are in the same workspaces as the current user

* Require Authentication: true
* Request
  * Method: GET
  * URL: `/api/users/current`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "users": [
            {
                "workspaceId": 1,
                "userId": 2,
                "nickname": "Accountant",
                "email": "daniel.smith@gmail.com",
                "profileImageUrl": "https://klack.com/profile.jpg",
                "role": "guest"
            },
            {
                "workspaceId": 1,
                "userId": 1,
                "nickname": "Manager",
                "email": "john.smith@gmail.com",
                "profileImageUrl": "https://klack.com/profile.jpg",
                "role": "admin"
            },
        ]
    }
    ```

### Get User Detail

Returns the information about a specific user

* Require Authentication: true
* Request
  * Method: GET
  * URL: `/api/users/:user_id`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "email": "john.smith@gmail.com",
        "activeWorkspaceId": 1
    }
    ```

* Error Response: User Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not found"
        ]
    }
    ```

### Edit User Active Workspace

Edit the active workspace of a specific user and return user's information

* Require Authentication: true
* Require Proper Authorization: User must be the in the workspace
* Request
  * Method: PUT
  * URL: `/api/users/:user_id/active_workspace`
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    {
        "active_workspace_id": 2,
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
            "activeWorkspaceId": 1
        },
        "prevActiveChannel": {
            "id": 2,
            "name": "general",
            "description": "This is the channel for product team",
            "creatorId": 1,
            "creatorEmail": "john.smith@gmail.com", 
            "workspaceId": 2,
            "createdAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "joinedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "lastViewedAt": "Wed, 20 Dec 2023 07:00:34 GMT",
            "messageNum": 1,
            "users": [
                1
            ]
        }
    }
    ```

* Error Response: User Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not found"
        ]
    }
    ```

* Error Response: User Not Authorized to Edit Active Workspace
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is only authorized to update their own active workspaces"
        ]
    }
    ```

* Error Response: User Not in Workspace
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must join the workspace before setting it as active workspace"
        ]
    }
    ```

## CHANNEL

### Get Channel Detail

Get the information about a specific channel

* Require Authentication: true
* Require Proper Authorization: User must be in the channel
* Request
  * Method: GET
  * URL: `/api/channels/:channel_id`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 2,
        "name": "Sample Channel",
        "description": "Here is the sample channel.",
        "creatorId": 1,
        "creatorEmail": "john.smith@gmail.com", 
        "workspaceId": 1,
        "createdAt": "Wed, 20 Dec 2023 05:00:34 GMT",
        "joinedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
        "lastViewedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
        "messageNum": 1,
        "users": [
            1
        ]
    }
    ```

* Error Response: Channel Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Channel is not found"
        ]
    }
    ```

* Error Response: User Not in Channel
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not in the channel"
        ]
    }
    ```

### Get Current User's Channels

Return the information about all the channels that the current user has joined

* Require Authentication: true
* Request
  * Method: GET
  * URL: `/api/channels/current`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "channels": [
            {
                "id": 1,
                "name": "general",
                "description": "This is the one channel that will always include everyone. It's a great spot for announcements and team-wide conversations.",
                "creatorId": 1,
                "creatorEmail": "john.smith@gmail.com", 
                "workspaceId": 1,
                "createdAt": "Wed, 20 Dec 2023 02:00:34 GMT",
                "joinedAt": "Wed, 20 Dec 2023 02:00:34 GMT",
                "lastViewedAt": "Wed, 20 Dec 2023 02:00:34 GMT",
                "messageNum": 1,
                "users": [
                    1
                ]
            }
            {
                "id": 2,
                "name": "Sample Channel",
                "description": "Here is the sample channel.",
                "creatorId": 1,
                "creatorEmail": "john.smith@gmail.com", 
                "workspaceId": 1,
                "createdAt": "Wed, 20 Dec 2023 05:00:34 GMT",
                "joinedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
                "lastViewedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
                "messageNum": 1,
                "users": [
                    1
                ]
            }
        ]
    }
    ```

### Create a New Channel

Create a new channel, join the channel, and return channel's information

* Require Authentication: true
* Require Proper Authorization: User must be in the workspace and set the workspace as active workspace. Channels in the workspace mustn't have duplicate names
* Request
  * Method: POST
  * URL: `/api/workspaces/:workspace_id/channels/new`
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    {
        "name": "Sample Channel",
        "description": "Here is the sample channel."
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
            "id": 1,
            "name": "Sample Workspace",
            "ownerId": 1,
            "activeChannelId": 2,
            "iconUrl": "https://klack.com/icon.jpg",
            "createdAt": "Wed, 20 Dec 2023 02:00:34 GMT",
            "joinedAt": "Wed, 20 Dec 2023 02:00:34 GMT"
        },
        "channel": {
            "id": 2,
            "name": "Sample Channel",
            "description": "Here is the sample channel.",
            "creatorId": 1,
            "creatorEmail": "john.smith@gmail.com", 
            "workspaceId": 1,
            "createdAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "joinedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "lastViewedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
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
            "workspaceId": 1,
            "content": "Joined",
            "systemMessage": true,
            "createdAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "updatedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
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
            "createdAt": "Wed, 20 Dec 2023 02:00:34 GMT",
            "joinedAt": "Wed, 20 Dec 2023 02:00:34 GMT",
            "lastViewedAt": "Wed, 20 Dec 2023 02:00:34 GMT",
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
            "name: Field cannot be longer than 80 characters."
        ]
    }
    ```

* Error Response: User Not in Workspace
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must join the workspace before creating channel"
        ]
    }
    ```

* Error Response: User Not Set Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must set the workspace as active workspace before creating channel"
        ]
    }
    ```

* Error Response: Duplicate Channel Name
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Channel with the same name already existed in the workspace"
        ]
    }
    ```

### Edit Channel

Edit a channel and return channel's information

* Require Authentication: true
* Require Proper Authorization: User must be in the channel as the channel creator or workspace admin, and set the channel as active channel and the workspace as active workspace. User mustn't edit the name of general channel. Channels in the workspace mustn't have duplicate names.

* Request
  * Method: PUT
  * URL: `/api/channels/:channel_id`
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    {
        "name": "Edited Channel",
        "description": "Here is the edited channel."
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "channel": {
            "id": 2,
            "name": "Edited Channel",
            "description": "Here is the edited channel.",
            "creatorId": 1,
            "creatorEmail": "john.smith@gmail.com", 
            "workspaceId": 1,
            "createdAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "joinedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "lastViewedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "messageNum": 3,
            "users": [
                1
            ]
        },
        "messages": [
            {
                "id": 3,
                "senderId": 1,
                "senderEmail": "john.smith@gmail.com", 
                "channelId": 2,
                "workspaceId": 1,
                "content": "Changed Channel Name",
                "systemMessage": true,
                "createdAt": "Wed, 20 Dec 2023 07:00:34 GMT",
                "updatedAt": "Wed, 20 Dec 2023 07:00:34 GMT",
                "attachments": []
                "replies": {}
            },
            {
                "id": 4,
                "senderId": 1,
                "senderEmail": "john.smith@gmail.com", 
                "channelId": 2,
                "workspaceId": 1,
                "content": "Changed Channel Description",
                "systemMessage": true,
                "createdAt": "Wed, 20 Dec 2023 07:00:34 GMT",
                "updatedAt": "Wed, 20 Dec 2023 07:00:34 GMT",
                "attachments": []
                "replies": {}
            }
        ]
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
            "name: Field cannot be longer than 80 characters."
        ]
    }
    ```

* Error Response: Channel Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Channel is not found"
        ]
    }
    ```

* Error Response: User Not in Channel
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not in the channel"
        ]
    }
    ```

* Error Response: User Not Set Active Channel or Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must set the channel as active channel and the workspace as active workspace before editing channel"
        ]
    }
    ```

* Error Response: Duplicate Channel Name
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Channel with the same name already existed in the workspace"
        ]
    }
    ```

* Error Response: Unauthorized to Edit General Channel Name
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not authorized to edit the general channel"
        ]
    }
    ```

### Add a Person to Channel

Add a person to the channel and return channel's information

* Require Authentication: true
* Require Proper Authorization: User must be in the channel and set the channel as active channel and the workspace as active workspace. Target user must in the workspace and not in the channel
* Request
  * Method: PUT
  * URL: `/api/channels/:channel_id/users/:user_id`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "channel": {
            "id": 2,
            "name": "Edited Channel",
            "description": "Here is the edited channel.",
            "creatorId": 1,
            "creatorEmail": "john.smith@gmail.com", 
            "workspaceId": 1,
            "createdAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "joinedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "lastViewedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "messageNum": 2,
            "users": [
                1,
                2
            ]
        },
        "message": {
            "id": 3,
            "senderId": 2,
            "senderEmail": "daniel.smith@gmail.com", 
            "channelId": 2,
            "workspaceId": 1,
            "content": "Joined",
            "systemMessage": true,
            "createdAt": "Wed, 20 Dec 2023 07:00:34 GMT",
            "updatedAt": "Wed, 20 Dec 2023 07:00:34 GMT",
            "attachments": []
            "replies": {}
        }
    }
    ```

* Error Response: Channel Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Channel is not found"
        ]
    }
    ```

* Error Response: Target User Not in Workspace
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Target user is not in the workspace"
        ]
    }
    ```

* Error Response: Unauthorized to Add User Themselves
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not authorized to add themselves to the channel"
        ]
    }
    ```

* Error Response: User Not in Channel
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not in the channel"
        ]
    }
    ```

* Error Response: User Not Set Active Channel or Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must set the channel as active channel and the workspace as active workspace before adding other users to the channel"
        ]
    }
    ```

* Error Response: Target User in Channel
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Target user is already in the channel"
        ]
    }

### Leave Channel

Leave a channel and return workspace's information

* Require Authentication: true
* Require Proper Authorization: User must be in the channel, not the channel creator, and set the channel as active channel and the workspace as active workspace. All users are not authorized to leave the general channel
* Request
  * Method: PUT
  * URL: `/api/channels/:channel_id/leave`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "workspace": {
            "id": 1,
            "name": "Sample Workspace",
            "ownerId": 1,
            "activeChannelId": 1,
            "iconUrl": "https://klack.com/icon.jpg",
            "createdAt": "Wed, 20 Dec 2023 02:00:34 GMT",
            "joinedAt": "Wed, 21 Dec 2023 02:00:34 GMT"
        }
    }
    ```

* Error Response: Channel Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Channel is not found"
        ]
    }
    ```

* Error Response: User Not in Channel
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not in the channel"
        ]
    }
    ```

* Error Response: User Not Authorized to Leave as Creator
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not authorized to leave the channel as the channel creator"
        ]
    }
    ```

* Error Response: User Not Authorized to Leave General Channel
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not authorized to leave the general channel"
        ]
    }
    ```

* Error Response: User Not Set Active Channel or Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must set the channel as active channel and the workspace as active workspace before leaving the channel"
        ]
    }
    ```

### Delete Channel

Delete a channel and return workspace's information

* Require Authentication: true
* Require Proper Authorization: User must be in the channel as the channel creator or workspace admin, and set the channel as active channel and the workspace as active workspace. All users are not authorized to delete the general channel
* Request
  * Method: DELETE
  * URL: `/api/channels/:channel_id`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "workspace": {
            "id": 1,
            "name": "Sample Workspace",
            "ownerId": 1,
            "activeChannelId": 1,
            "iconUrl": "https://klack.com/icon.jpg",
            "createdAt": "Wed, 20 Dec 2023 02:00:34 GMT",
            "joinedAt": "Wed, 21 Dec 2023 02:00:34 GMT"
        }
    }
    ```

* Error Response: Channel Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Channel is not found"
        ]
    }
    ```

* Error Response: User Not Authorized to Delete
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not authorized to delete the channel"
        ]
    }
    ```

* Error Response: User Not Authorized to Delete General Channel
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not authorized to delete the general channel"
        ]
    }
    ```

* Error Response: User Not Set Active Channel or Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must set the channel as active channel and the workspace as active workspace before deleting the channel"
        ]
    }
    ```

## INVITATION

### Get Current Users' Received Invitations

Get the information about all the invitations that the current user received

* Require Authentication: true

* Request
  * Method: GET
  * URL: `/api/invitations/received`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "receivedInvitations": [
            {
                "id": 1,
                "senderEmail": "john.smith@gmail.com", 
                "recipientEmail": "daniel.smith@gmail.com",
                "workspaceId": 1,
                "workspaceName": "Sample Workspace 1",
                "status": "pending",
                "createdAt": "Wed, 20 Dec 2023 07:00:34 GMT"
            },
            {
                "id": 2,
                "senderEmail": "mark.smith@gmail.com", 
                "recipientEmail": "daniel.smith@gmail.com",
                "workspaceId": 2,
                "workspaceName": "Sample Workspace 2",
                "status": "pending",
                "createdAt": "Wed, 20 Dec 2023 08:00:34 GMT"
            },
        ]
    }
    ```

### Get Current Users' Sent Invitations

Get the information about all the invitations that the current user sent

* Require Authentication: true

* Request
  * Method: GET
  * URL: `/api/invitations/sent`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "sentInvitations": [
            {
                "id": 1,
                "senderEmail": "john.smith@gmail.com", 
                "recipientEmail": "daniel.smith@gmail.com",
                "workspaceId": 1,
                "workspaceName": "Sample Workspace 1",
                "status": "pending",
                "createdAt": "Wed, 20 Dec 2023 07:00:34 GMT"
            },
            {
                "id": 3,
                "senderEmail": "john.smith@gmail.com", 
                "recipientEmail": "bruce.smith@gmail.com",
                "workspaceId": 1,
                "workspaceName": "Sample Workspace 1",
                "status": "pending",
                "createdAt": "Wed, 20 Dec 2023 08:00:34 GMT"
            },
        ]
    }
    ```

### Send Invitation

Invite a user to join the workspace and return invitation's information

* Require Authentication: true
* Require Proper Authorization: User must be in the workspace as the workspace admin and set the workspace as active workspace. Target user mustn't be in the workspace and have pending invitations associated with the workspace

* Request
  * Method: POST
  * URL: `/api/workspaces/:workspace_id/invitations/new`
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    {
        "recipient_email": "daniel.smith@gmail.com"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "senderEmail": "john.smith@gmail.com", 
        "recipientEmail": "daniel.smith@gmail.com",
        "workspaceId": 1,
        "workspaceName": "Sample Workspace 1",
        "status": "pending",
        "createdAt": "Wed, 20 Dec 2023 07:00:34 GMT"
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
            "recipient_email: user <email> is not found"
        ]
    }
    ```

* Error Response: User Not in Workspace
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not in the workspace"
        ]
    }
    ```

* Error Response: User Not Authorized to Send Invitation
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not authorized to send invitations"
        ]
    }
    ```

* Error Response: User Not Set Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must set the workspace as active workspace before sending invitations"
        ]
    }
    ```

* Error Response: Unauthorized to Invite Themselves
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not authorized to send invitations to themselves"
        ]
    }
    ```

* Error Response: Target User in Workspace
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User <email> is already in the workspace"
        ]
    }
    ```

* Error Response: Target User Has Pending Invitation
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User <email> has already received a invitation"
        ]
    }
    ```

### Ignore Invitation

Ignore a invitation and return invitation's information

* Require Authentication: true
* Require Proper Authorization: User must be the recipient and invitation must be pending

* Request
  * Method: PUT
  * URL: `/api/invitations/:invitation_id/ignore`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "senderEmail": "john.smith@gmail.com", 
        "recipientEmail": "daniel.smith@gmail.com",
        "workspaceId": 1,
        "workspaceName": "Sample Workspace 1",
        "status": "ignored",
        "createdAt": "Wed, 20 Dec 2023 07:00:34 GMT"
    }
    ```

* Error Response: Invitation Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Invitation is not found"
        ]
    }
    ```

* Error Response: User Not Recipient
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not authorized to ignore the invitation"
        ]
    }
    ```

* Error Response: Invitation Not Pending
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Invitation is not pending"
        ]
    }
    ```

### Accept Invitation

Accept a invitation and return invitation's information

* Require Authentication: true
* Require Proper Authorization: User must be the recipient and invitation must be pending

* Request
  * Method: PUT
  * URL: `/api/invitations/:invitation_id/accept`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "senderEmail": "mark.smith@gmail.com", 
        "recipientEmail": "daniel.smith@gmail.com",
        "workspaceId": 2,
        "workspaceName": "Sample Workspace 2",
        "status": "accepted",
        "createdAt": "Wed, 20 Dec 2023 08:00:34 GMT"
    }
    ```

* Error Response: Invitation Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Invitation is not found"
        ]
    }
    ```

* Error Response: User Not Recipient
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is not authorized to ignore the invitation"
        ]
    }
    ```

* Error Response: Invitation Not Pending
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Invitation is not pending"
        ]
    }
    ```

## MESSAGE

### Get Latest Messages

Get the latest or all unread messages in the channels that the current user has joined and return messages' information

* Require Authentication: true

* Request
  * Method: GET
  * URL: `/api/messages/current?size=`
  * Query Parameters:
    * size: integer, minimum: 1, default: 50
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "messages": [
            {
                "id": 2,
                "senderId": 2,
                "senderEmail": "daniel.smith@gmail.com", 
                "channelId": 1,
                "workspaceId": 1,
                "content": "Joined",
                "systemMessage": true,
                "createdAt": "Wed, 21 Dec 2023 02:00:34 GMT",
                "updatedAt": "Wed, 21 Dec 2023 02:00:34 GMT",
                "attachments": [],
                "replies": {}
            },
            {
                "id": 1,
                "senderId": 1,
                "senderEmail": "john.smith@gmail.com", 
                "channelId": 2,
                "workspaceId": 1,
                "content": "Joined",
                "systemMessage": true,
                "createdAt": "Wed, 20 Dec 2023 02:00:34 GMT",
                "updatedAt": "Wed, 20 Dec 2023 02:00:34 GMT",
                "attachments": [],
                "replies": {}
            }
        ]
    }
    ```

### Get Channel Messages

Get the latest messages in channel and return messages' information

* Require Authentication: true

* Request
  * Method: GET
  * URL: `/api/channels/:channel_id/messages?size=&page=`
  * Query Parameters:
    * size: integer, minimum: 1, default: 50
    * page: integer, minimum: 1, default: 1
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "messages": [
            {
                "id": 2,
                "senderId": 2,
                "senderEmail": "daniel.smith@gmail.com", 
                "channelId": 1,
                "workspaceId": 1,
                "content": "Joined",
                "systemMessage": true,
                "createdAt": "Wed, 21 Dec 2023 02:00:34 GMT",
                "updatedAt": "Wed, 21 Dec 2023 02:00:34 GMT",
                "attachments": [],
                "replies": {}
            },
            {
                "id": 1,
                "senderId": 1,
                "senderEmail": "john.smith@gmail.com", 
                "channelId": 1,
                "workspaceId": 1,
                "content": "Joined",
                "systemMessage": true,
                "createdAt": "Wed, 20 Dec 2023 02:00:34 GMT",
                "updatedAt": "Wed, 20 Dec 2023 02:00:34 GMT",
                "attachments": [],
                "replies": {}
            }
        ]
    }
    ```

* Error Response: Channel Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Channel is not found"
        ]
    }
    ```

### Send Message

Send a message in the channel and return message's information

* Require Authentication: true
* Require Proper Authorization: User must be in the channel, and set the channel as active channel and the workspace as active workspace

* Request
  * Method: POST
  * URL: `/api/channels/:channel_id/messages/new`
  * Headers:
    * Content-Type: multipart/form-data
  * Body: 
    * content: "Sample Message"
    * attachments: image.jpg, text.doc

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "message": {
            "id": 2,
            "senderId": 1,
            "senderEmail": "john.smith@gmail.com", 
            "channelId": 1,
            "workspaceId": 1,
            "content": "Sample Message",
            "systemMessage": false,
            "createdAt": "Wed, 20 Dec 2023 09:00:34 GMT",
            "updatedAt": "Wed, 20 Dec 2023 09:00:34 GMT",
            "attachments": [
                "https://klack.com/image.jpg",
                "https://klack.com/text.doc"
            ]
            "replies": {}
        },
        "channel": {
            "id": 1,
            "name": "general",
            "description": "This is the one channel that will always include everyone. It's a great spot for announcements and team-wide conversations.",
            "creatorId": 1,
            "creatorEmail": "john.smith@gmail.com", 
            "workspaceId": 1,
            "createdAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "joinedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "lastViewedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "messageNum": 2,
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
            "content: This field is required"
        ]
    }
    ```


* Error Response: Channel Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Channel is not found"
        ]
    }
    ```

* Error Response: User Not in Channel
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must join the channel before sending messages"
        ]
    }
    ```

* Error Response: User Not Set Active Channel or Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must set the channel as active channel and the workspace as active workspace before sending messages"
        ]
    }
    ```

### Edit Message

Edit a message and return message's information

* Require Authentication: true
* Require Proper Authorization: User is only authorized to edit the message sent by themselves and must set the channel as active channel and the workspace as active workspace

* Request
  * Method: PUT
  * URL: `/api/messages/:message_id`
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    {
        "content": "Edited Message"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "message": {
            "id": 2,
            "senderId": 1,
            "senderEmail": "john.smith@gmail.com", 
            "channelId": 1,
            "workspaceId": 1,
            "content": "Edited Message",
            "systemMessage": false,
            "createdAt": "Wed, 20 Dec 2023 09:00:34 GMT",
            "updatedAt": "Wed, 20 Dec 2023 10:00:34 GMT",
            "attachments": [
                "https://klack.com/image.jpg",
                "https://klack.com/text.doc"
            ]
            "replies": {}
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
            "content: This field is required"
        ]
    }
    ```


* Error Response: Message Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Message is not found"
        ]
    }
    ```

* Error Response: User Not Authorized to Edit
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is only authorized to edit the messages sent by themselves"
        ]
    }
    ```

* Error Response: User Not Set Active Channel or Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must set the channel as active channel and the workspace as active workspace before editing message"
        ]
    }
    ```

### Delete Message

Delete a message and return channel's information

* Require Authentication: true
* Require Proper Authorization: User is only authorized to delete the message sent by themselves and must set the channel as active channel and the workspace as active workspace

* Request
  * Method: DELETE
  * URL: `/api/messages/:message_id`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "messageId": 2 
        "channel": {
            "id": 1,
            "name": "general",
            "description": "This is the one channel that will always include everyone. It's a great spot for announcements and team-wide conversations.",
            "creatorId": 1,
            "creatorEmail": "john.smith@gmail.com", 
            "workspaceId": 1,
            "createdAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "joinedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "lastViewedAt": "Wed, 20 Dec 2023 05:00:34 GMT",
            "messageNum": 1,
            "users": [
                1
            ]
        }
    }
    ```

* Error Response: Message Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Message not found"
        ]
    }
    ```

* Error Response: User Not Authorized to Delete
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is only authorized to delete the messages sent by themselves"
        ]
    }
    ```

* Error Response: User Not Set Active Channel or Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must set the channel as active channel and the workspace as active workspace before deleting message"
        ]
    }
    ```

## REPLY

### Send Reply

Reply to a message and return reply's information

* Require Authentication: true
* Require Proper Authorization: User must set the channel as active channel and the workspace as active workspace

* Request
  * Method: POST
  * URL: `/api/messages/:message_id/replies/new`
  * Headers:
    * Content-Type: application/json
  * Body: 
    ```json
    {
        "content": "Sample Reply"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "reply": {
            "id": 2,
            "messageId": 2
            "senderId": 1,
            "senderEmail": "john.smith@gmail.com", 
            "content": "Sample Reply",
            "createdAt": "Wed, 20 Dec 2023 11:00:34 GMT",
            "updatedAt": "Wed, 20 Dec 2023 11:00:34 GMT"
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
            "content: This field is required"
        ]
    }
    ```

* Error Response: Message Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Message is not found"
        ]
    }
    ```

* Error Response: User Not Set Active Channel or Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must set the channel as active channel and the workspace as active workspace before replying to message"
        ]
    }
    ```


### Edit Reply

Edit a reply and return reply's information

* Require Authentication: true
* Require Proper Authorization: User is only authorized to edit the reply sent by themselves and must set the channel as active channel and the workspace as active workspace

* Request
  * Method: PUT
  * URL: `/api/replies/:reply_id`
  * Headers:
    * Content-Type: application/json
  * Body: 
    ```json
    {
        "content": "Edited Reply"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "reply": {
            "id": 2,
            "messageId": 2
            "senderId": 1,
            "senderEmail": "john.smith@gmail.com", 
            "content": "Edited Reply",
            "createdAt": "Wed, 20 Dec 2023 11:00:34 GMT",
            "updatedAt": "Wed, 20 Dec 2023 11:00:34 GMT"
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
            "content: This field is required"
        ]
    }
    ```

* Error Response: Reply Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Reply is not found"
        ]
    }
    ```

* Error Response: User Not Authorized to Edit
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is only authorized to edit the reply sent by themselves"
        ]
    }
    ```

* Error Response: User Not Set Active Channel or Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must set the channel as active channel and the workspace as active workspace before editing reply"
        ]
    }
    ```

### Delete Reply

Delete a reply and return message's ID

* Require Authentication: true
* Require Proper Authorization: User is only authorized to delete the reply sent by themselves and must set the channel as active channel and the workspace as active workspace

* Request
  * Method: DELETE
  * URL: `/api/replies/:reply_id`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "replyId": 1,
        "messageId": 2
    }
    ```

* Error Response: Reply Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "Reply is not found"
        ]
    }
    ```

* Error Response: User Not Authorized to Edit
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User is only authorized to delete the reply sent by themselves"
        ]
    }
    ```

* Error Response: User Not Set Active Channel or Active Workspace Correctly
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "User must set the channel as active channel and the workspace as active workspace before deleting reply"
        ]
    }
    ```
