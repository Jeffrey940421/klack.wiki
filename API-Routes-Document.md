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
    {"errors":["Unauthorized"]}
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
        "email": "kathleen.shaw@klack.com",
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
        "email": "kathleen.shaw@klack.com",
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
        "email": "kathleen.shaw@klack.com",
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