## Users
### Sign Up
* As an unauthorized and unauthenticated user, I want to sign up on the sign-up page
    * When I am on the sign-up page:
        * I would like to see a sign-up form, where I can enter my email and preferred password to sign up
        * I would like to be logged in automatically after successful sign up
        * I would like to be prompted to create a new workplace or able to receive invitations to join any existing groups after successful sign up
    * When I enter invalid data on the sign-up form:
        * I would like to see the error message under the corresponding field and reproduce the form with valid entries

### Log In
* As an unauthenticated user
    * when I am on pages other than the login or signup page:
        * I would like to be redirected to the login page
* As a registered and unauthenticated user, I want to log in on the log-in page
    * When I'm on the login page:
        * I would like to see a login form, where I can enter my email and password to log in
        * I would like to be authenticated after successful login
    * When I enter invalid data on the login form:
        * I would like to see the error message under the corresponding field and reproduce the form with valid entries

### Log Out
* As a authenticated user, I want to log out through the log-out button on the profile dropdown menu
    * When I am on any page of the site:
        * I would like be able to log out and be redirected to the login page

### Demo User
* As an unregistered and unauthenticated user, I want to visit the site as a guest without signing up or logging in through a demo user button on the login page
    * When I am on the login pages:
        * I would like to click on the demo user button to log in and get access as a normal user.

### Update Profile
* As a logged in user who has joined a workspace, I want to update my nickname and profile image in the workspace
    * When I click the edit profile button in the profile dropdown menu:
        * I would like to edit my nickname and profile image for the current workspace on the profile edit modal that pops up
    * After the profile update:
        * I would like to see the edited nickname and profile image on the profile dropdown menu
    * When I enter invalid data on the profile edit modal:
        * I would like to see the error message under the corresponding field and reproduce the form with valid entries

## Workspace
### View Workspace
* As a logged in user with joined workspaces, I would like to see all the workspaces that I have joined and a create workspace button on the workspace sidebar
* As a logged in user without joined workspace, I would like to see a landing page with the create workspace button 

### Create Workspace
* As a logged in user, I want to create a workspace on the workspace creation modal
    * When I click the create workspace button:
        * I would like to see the workspace creation modal
    * When I am on the workspace creation modal:
        * I would like to see a workspace creation form, where I can enter the workspace name and my nickname in the new workspace, and upload workspace icon and my profile image in the new workspace
    * After the workspace creation:
        * I would like to see the new workspace on the workspace sidebar
        * I would like to be joined into the new workspace as an admin and switch to the new workspace
        * I would like to see a general channel, which is created automatically within the workspace, on the channel sidebar 
        * I would like to be joined into the general channel as the creator and switch to the general channel
    * When I enter invalid data on the workspace creation modal:
        * I would like to see the error message under the corresponding field and reproduce the form with valid entries

### Invite User
* As the workspace admin, I want to invite existing users to join the workspace
    * When I click the add coworkers button on the channel sidebar or channel dropdown menu:
        * I would like to see a user invitation form, where I can enter multiple user emails to invite them joining the workspace
    * When I enter non-existing user email on the user invitation form:
        * I would like to see the error message under the corresponding field and reproduce the form with valid entries

### Join Workspace
* As a logged-in user, I want to join workspaces by accepting invitations sent from workspace admins
    * When I click the notification button:
        * I would like to see a list of pending invitations
    * When I accept an invitation:
        * I would like to see a profile creation modal, where I can enter my nickname in the new workspace and upload my profile image in the new workspace
    * After the workspace creation:
        * I would like to see the new workspace on the workspace sidebar
        * I would like to be joined into the new workspace as a guest and switch to the new workspace
        * I would like to see a general channel, which is created automatically within the workspace, on the channel sidebar 
        * I would like to be joined into the general channel as a member and switch to the general channel
    * When I enter invalid data on the profile creation modal:
        * I would like to see the error message under the corresponding field and reproduce the form with valid entries

### Update Workspace
* As the admin of workspace, I want to update the workspace name and icon
    * When I click the edit workspace button on the workspace dropdown menu:
        * I would like to edit the workspace name and icon on the workspace update modal that pops up
    * When I enter invalid data on the workspace update modal:
        * I would like to see the error message under the corresponding field and reproduce the form with valid entries

### Delete Workspace
* As the admin of workspace, I want to delete the workspace
    * When I click the delete workspace button on the workspace dropdown menu:
        * I would like to delete the workspace, and switch to the first workspace on the workspace sidebar or be redirected to the landing page if this is the only workspace that I have joined

### Leave Workspace
* As a non-owner member of workspace, I want to leave the workspace
    * When I click the leave workspace button on the workspace dropdown menu:
        * I would like to leave the workspace, and switch to the first workspace on the workspace sidebar or be redirected to the landing page if this is the only workspace that I have joined

## Channel
### View Channel
* As a logged in user, I would like to see all the channels that I have joined in the current workspace on channel sidebar
    * When I click the channel details button on the channel dropdown menu:
        * I would like to view the channel name and description in the about tab
        * I would like to view and search for the current users in the channel in the members tab

### Create Channel
* As the admin of workspace, I want to create a channel on the channel creation modal
    * When I click the create channel button:
        * I would like to see the channel creation modal
    * When I am on the channel creation modal:
        * I would like to see a channel creation form, where I can enter the channel name and description
    * After the channel creation:
        * I would like to see the new channel on the channel sidebar
        * I would like to be joined into the new channel as the creator and switch to the new channel
    * When I enter invalid data on the channel creation modal:
        * I would like to see the error message under the corresponding field and reproduce the form with valid entries

### Add User to Channel
* As the member of channel, I want to add other users in the workspace into the channel
    * When I click the add user button on the channel dropdown menu:
        * I would like to see the add user modal
    * When I am on the add user modal:
        * I would like to search for the users in workspace by name or email and add them to the channel

### Update Channel
* As the admin of workspace or the creator of channel, I want to update the channel name and description
    * When I click the edit channel button on the channel dropdown menu:
        * I would like to see the channel update modal
    * When I am on the channel update modal:
        * I would like to edit the channel name and description
    * When I enter invalid data on the channel update modal:
        * I would like to see the error message under the corresponding field and reproduce the form with valid entries

### Delete Channel
* As the admin of workspace or the creator of channel, I want to delete the channel
    * When I click the delete channel button on the channel dropdown menu:
        * I would like to delete the channel, and switch to the general channel of the workspace

### Leave Channel
* As the non-creator member of channel, I want to leave the channel
    * When I click the leave channel button on the channel dropdown menu:
        * I would like to leave the channel, and switch to the general channel of the workspace

## Message
### View Message
* As a member of channel, I would like to see all the messages in the channel in chat box

### Send Message
* As a member of channel, I want to send message in the channel
    * When I enter text in the editor of channel and click submit button:
        * I would like the message to be sent to the channel and all the members in the channel are able to see it
        * I would like to see the message comes with my nickname, profile image, and the datetime it was sent

### Update Message
* As a member of channel, I want to edit the messages I sent in the channel
    * When I click the edit message button on the message dropdown menu:
        * I would like to see an editor replacing the message content, where I can edit the message content
    * When I click the save button below the editor:
        * I would like to see the edited message content replacing the editor

### Delete Message
* As a member of channel, I want to delete the messages I sent in the channel
    * When I click the delete message button on the message dropdown menu:
        * I would like to see the message disappearing from the chat box

## Reply
### View Reply
* As a member of channel, I want to see all the replies for each message in the channel
    * I would like to see the number of replies below the message content
    * When I click the reply number below the message content or the reply button on the message dropdown menu:
        * I would like to see a thread drawer, where I can see the selected message, all the replies of the message, and an editor

### Send Reply
* As a member of channel, I want to send reply to the message in the channel
    * When I enter text in the editor of thread drawer and click submit button:
        * I would like the reply to be sent to the message thread and all the members in the channel are able to see it
        * I would like to see the reply comes with my nickname, profile image, and the datetime it was sent

### Update Reply
* As a member of channel, I want to edit the replies I sent in the message thread
    * When I click the edit reply button on the reply dropdown menu:
        * I would like to see an editor replacing the reply content, where I can edit the reply content
    * When I click the save button below the editor:
        * I would like to see the edited reply content replacing the editor

### Delete Reply
* As a member of channel, I want to delete the replies I sent in the message thread
    * When I click the delete reply button on the reply dropdown menu:
        * I would like to see the reply disappearing from the thread drawer

## Future Features
* Add reaction to a message
* Delete reaction to a message
* Upload attachments with message
* Search message with keywords and locate the message in chat box
