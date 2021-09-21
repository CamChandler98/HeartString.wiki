***Replace default README File***

**User Story**
As a Project Manager, I want to see a completed Readme file so that I can understand more about your project. 
**Acceptance Criteria**
- [ ] Readme located at the root of your project has been updated with info from the wiki.  
See https://github.com/adamLovettApps/JamOut/blob/main/README.md for an example. 



***Replace default favicon File***

**User Story**
As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs. 

**Acceptance Criteria**
- [ ] Favicon has been updated from the default icon provided by the project starter. See https://www.favicon-generator.org/ for a simple favicon generator 



***Deploy for the first time***

**User Story**
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently. 

**Acceptance Criteria**
- [ ] The cloned starter app has been deployed to Heroku.



***Create About Links on the Home Page***

**User Story**
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project. 

**Acceptance Criteria**
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your application 



***Sign Up Functionality***

**User Story**
As a User, I want to create an account so I can use the website. 

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user has some indication that the user is now logged in. 



***Login Functionality***

**User Story**
As a User, I want to login with my previously created account so I can use the website.
 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
- [ ] A message is displayed to the user indicating that the user has successfully logged in (optional) 
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 



***Error handling Complete***

**User Story**
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application. 

**Acceptance Criteria**
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid. 
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid. 









***Logout Functionality Complete***

**User Story**
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 



***Demo Login Functionality Complete***

**User Story**
As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.  

**Acceptance Criteria**
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.



***Auth Styling Complete***

**User Story**
As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided. 
**NOTE**: Specific style choices are up to you. But use common sense given your time, ability and wireframes. 
**Acceptance Criteria**
- [ ] Sign up and Login forms have been styled appropriately. 



***Can Read Hearts***
** User Story**
As I signed in user I would like to view my posts so that I can see what I have posted
**Acceptance Criteria**
-[ ] User can see their hearts on their profile and the home page
**User Story**
As a signed in user I would like to see the posts of others so I can see how they feel
**Acceptance Criteria**
-[ ] User can see the posts of those they follow on their home page




***Can Create A Heart***
**User Story**
As a signed in user I would like to be able to create a post so that I can share my thoughts and make connections
**Acceptance Criteria**
-[ ] an easily accessible button ,when the button is clicked a form is displayed to type in content.
-[ ] form is a form on the home page but a modal elsewhere
-[ ] images can be included with a post
-[ ] post cannot be submitted without content or with text content exceeding 250 characters



*** Can Update Heart***
**User Story**
As a signed in user I would like to change the content of my post so that if I made an error I can update the post
**Acceptance Criteria**
-[ ] alongside the post is a button that displays a form to edit the content of the post
-[ ] post is marked as edited after any changes are made
-[ ] edits are also validated for content and length



***Can Delete Hearts***
**User Story**
As I signed in user whenever I see my post I would like the option to delete it so I can take back what I have said
**Acceptance Criteria**
-[ ] there should be a button associated with the post that when clicked brings up a prompt that asks the user if they want to delete, when confirmed the post is deleted.
-[ ] A message should be displayed indicating the post has been deleted 



*** Can Reply to Hearts***
**User Story**
As a signed in user I would like to be able to comment on hearts so that I can tell people what they made me think and form connections
**Acceptance Criteria**
- [ ] there should be a reply button beneath a post that when clicked displays a form to send a reply
-[ ] reply should have validations to ensure there is content and that the content is less than 250 characters



***Can Edit Replies***
** User Story**
As a signed in user I would like to be able to edit my comments so I can chage my mind about what I wanted to say

**Acceptance Criteria**
-[ ] alongside the reply is a button that displays a form to edit the content of the reply
-[ ] reply is marked as edited after any changes are made
-[ ] edits are also validated for content and length



***Can Delete Replies***
**User Story**
As a signed in user I would like to be able to delete my replies so that I can take back what I said

**Acceptance Criteria**
-[ ] there should be a button associated with the post that when clicked brings up a prompt that asks the user if they want to delete, when confirmed the post is deleted.
-[ ] A message should be displayed indicating the post has been deleted.



***Can Make Strings***
**User Story**
As a signed in user I would like to be able to make short surveys to gauge feelings and make connections

**Acceptance Criteria**
-[ ] an easily accessible button ,when the button is clicked a form is displayed to type in content.
-[ ] form is a form on the home page but a modal elsewhere
-[ ] images can be included with a string
-[ ] strings must have at least two options
-[ ] strings can only have four options



***Can Edit Strings***
**User Story**
As a signed in user I would like to be able to make edit my strings in case I made a mistake that I want to correct

**Acceptance Criteria**
-[ ] a button associated with a string that allows the user to edit the question and answers of their string
-[ ] strings must have at least two options
-[ ] strings can only have four options





***Can Delete Strings***

**User Story**
As a signed in user I would like to be able to delete my strings so that I can remove content I don’t want

**Acceptance Criteria**
-[ ] a button associated with a string that when clicked bring up a deletion prompt



***Can Make Connections***

**User Story**
As a signed in user I would like to be able to make a connection with a person from their answer on my heart.

**Acceptance Criteria**
-[ ] a button associated with a reply on the user’s heart that let’s them  make a connection with the owner of a heart 


***Can Read Connections***

**User Story**
As a signed in user I would like to be able to see my past connections so that I can look back at what i’ve done

**Acceptance Criteria**
-[ ] a section on a user's profile that shows past connections.


*** Can Delete Connections***

**User Story**
As a signed in user I would like to be able to delete connections so that I can remove them if I change my mind

**Acceptance Criteria**
-[ ] a button on a connection that allows you to remove it 



*** Can Send a Message***

**User Story**
As a signed in user I would like to be able to send messages to a connection so that I can deepen the connection

**Acceptance Criteria**
-[ ] a button on a connection that let’s a user send a message
-[ ] a form that allows a user to enter text and send to their connection




*** Can Edit a Message***

**User Story**
As a signed in user I would like to be able to edit a message before it is seen in case I want to change my mind

**Acceptance Criteria**
-[ ] a button that displays an edit field that when submitted edits the message



***Can Delete a Message***

**User Story**
As a signed in user I would like to be able to delete a message in case I decided I didnt want to say that

**Acceptance Criteria**
-[ ] button with delete prompt




***Can View A Profile***

**User Story**
As a signed in user I would like to be able to view a profile so I can easily access information about a user

**Acceptance Criteria**
-[ ] There should be a profile page
-[ ] should be able to view expired hearts
-[ ] should be able to follow/unfollow



***Can Edit My Profile***

**User Story**
As a signed in user I would like to be able to edit my profile so that I can update information about myself

**Acceptance Criteria**
-[ ] On the profile page there should be an edit button that when clicked brings up a form  to submit an edit of the user's display name, bio and profile pic. 
-[ ] display name must be present 



***Can Delete My Profile***

**User Story**
As a signed in user I would like to delete my profile so that it doesn't exist on the site anymore

**Acceptance Criteria**
-On the profile page there should be a delete button hat when clicked brings up a confirmation prompt which deletes a profile upon submission
- [ ] should be redirected to a splash page after deletion 



