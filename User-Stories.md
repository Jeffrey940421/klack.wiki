# Users
### Sign Up
* As an unauthorized and unauthenticated user, I want to be able to sign up on the sign-up page
    * When I am on the sign-up page:
        * I would like to see a sign-up form, where I can enter my email and preferred password to sign up
        * I would like to be logged in automatically after successful sign up
        * I would like to be prompted to create a new workplace or able to receive invitations to join any existing groups after successful sign up
    * When I enter invalid data on the sign-up form:
        * I would like to see the validation error message under the corresponding field and reproduce the form with valid entries

### Log In
* As an unauthenticated user
    * when I am on pages other than the login or signup page:
        * I would like to be redirected to the login page
* As a registered and unauthenticated user, I want to be able to log in on the log-in page
    * When I'm on the login page:
        * I would like to see a login form, where I can enter my email and preferred password to sign up
        * I would like to be logged in after successful login
    * When I enter invalid data on the login form:
        * I would like to see the validation error message under the corresponding field and reproduce the form with valid entries

### Log Out
* As a authenticated user, I want to log out through the log-out button in the profile dropdown menu
    * When I am on any page of the site:
        * I would like be able to log out and be redirected to the login page

### Demo User
* As an unregistered and unauthenticated user, I would like to visit the site as a guest without signing up or logging in through a demo user button on the login page
    * When I am on the login pages:
        * I would like to click on the demo user button to log in and get access as a normal user.

### Update Profile
* As a logged in user who has joined a workspace, I would like to be able to update my nickname and profile image in the workspace
    * When I click the edit button in the profile dropdown menu:
        * I would like to edit my nickname and profile image for the current workspace on the profile edit modal that pops up

# Workspace
### View Workspace
* As a logged in user, I would like to see all the workspaces that I have joined on the workspace sidebar

### Create Workspace
* As a logged in user, I would like to create a workspace on the workspace creation page
    * When I am on the workspace creation page:
        * I would like to see a workspace creation form, where I can enter the workspace name, my nickname in the new workspace and upload my profile image in the new workspace
    * After the workspace creation:
        * I would like to see the new workspace on the workspace sidebar
        * I would like to be joined into the new workspace as admin, which gives the authorization to invite other users to join this workspace and create more channels in this workspace, and switch to the new workspace
        * I would like to be joined into the general channel that is created automatically with the workspace creation

### Invite User
* As the admin of workspace, I would like to invite existing users to join the workspace
    * When I click the add coworkers button on the channel sidebar:
        * I would like to see a user invitation form, where I can enter multiple user emails to invite them joining the workspace
    * When I enter non-existing user email on the user invitation form:
        * I would like to see an error message under the field after I click the submit button and reproduce the form with entries

### Join Workspace
* As a logged-in user, I would like to be able to receive invitation from workspace admin to join a workspace
    * When I accept the invitation
        * I would like to be prompted to enter my nickname in the new workspace and upload my profile image in the new workspace
    * After I join the workspace:
        * I would like to be joined into the general channel that is created automatically with the workspace creation

### Update Workspace
* As the admin of workspace, I would like to be able to update the workspace name and icon
    * When I click the edit button on the workspace dropdown menu:
        * I would like to edit the workspace name and icon on the workspace edit modal that pops up

### Delete workspace
* As the admin of workspace, I would like to be able to delete the workspace
    * When I click the edit button on the workspace dropdown menu:
        * I would like to delete the workspace on the workspace edit modal that pops up
 
# Channel
### View Channel
* As a logged in user, I would like to see all the channels that I have joined in the current workspace on channel sidebar
* As a normal user, I would like to view the channel name and description, or leave the channel in the about tab of channel detail modal
* As a normal user, I would like to view the current users in the channel in the members tab of the channel detail modal

### Create Channel
* As the admin of workspace, I would like to be able to create channel
    * When I click the add channels button on the channel sidebar:
        * I would like to see a channel creation form, where I can enter the channel name and description
        * I would like to be joined into the new channel after the successful channel creation
    * When I enter invalid data on the channel creation form (e.g. duplicate channel name):
        * I would like to see the validation error message under the corresponding field and reproduce the form with valid entries

### Invite User
* As the admin of workspace, I would like to be able to invite users that are in the current workspace into a channel
    * When I enter the nickname in the members tab of the channel detail modal:
        * I would like to see all the matching users that are not in the channel and add them to the channel

### Update Channel
* As the admin of workspace, I would like to update the channel name and description
    * When I open the channel detail modal:
        * I would like to see the options to edit the channel name and description

### Delete Channel
* As the admin of workspace, I would like to delete the channel
    * When I open the channel detail modal:
        * I would like to see the options to delete the channel

# Message
### Create Message
* As a member of the channel, I would like to send message in the channel
    * When I enter text in the text area of channel and click submit button:
        * I would like the text to be sent to the channel and all the members in the channel are able to see it
        * I would like to see the message comes with my nickname, profile image, and the datetime it was sent


# Bonus Features
* Edit Message
* Delete Message
* Send reply to a message
* Add reaction to a message
* Upload image/video/other files with message
* mention a channel member in the message
