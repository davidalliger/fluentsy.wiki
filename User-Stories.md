# Profiles
## C: Create a Profile
As a registered and logged-in user, I want to be able to create a profile so that I can express myself.
### Acceptance Criteria
- Upon signing up, I will encounter a modal form asking me for additional information. This form will ask me about my native language, which language I am currently learning and my proficiency level in that language. There will be a short message indicating that I will be able to add more languages later. At the bottom of this form, there will be a button that says "Next." When clicked, this button will submit the form.
- If I submit this form with invalid data, the form will remain, populated with my previous responses. I will receive one or more error messages explaining why the data is invalid (Please select a native language, Please select a language, Please select a proficiency level).
- If I submit this form with valid data, the modal will render another form asking for more information. On this form, there will be a field in which I can enter my birthday, a checkbox indicating whether or not I would like my age displayed on my profile, fields for country and time zone, and a text area where I can enter a brief paragraph introducing myself to prospective conversation partners. A button at the bottom of the form will read "Next." When I click this button, the form will be submitted.
- Underneath the submit button, there will be a link that reads "Skip this step." When I click this link, I will be brought to the final form in the sign-up process.
- If I submit this form with invalid data, it will be assumed that I want to skip this step, and I will be brought to the final form in the sign-up process.
- If I submit the form with valid data, I will be brought to the final form of the sign up process. Here I will have the opportunity to add a profile image. At the bottom of this form, there will be a button that says "Submit." When I click this button, the form will be submitted.
- Underneath the submit button, there will be a link that reads "Skip this step." When I click this link, my new account will be created and I will be redirected to my new profile page.
- If I submit the form with invalid data, it will be assumed that I want to skip this step. My new account will be created and I will be redirected to my new profile page.
- If I submit the form with valid data, my new account will be created and I will be redirected to my new profile page.
## R. View Profiles
- In the navigation bar, there will be a button that says, 'Find conversation partners.' When I click this link, the users feed will be rendered.
- The users feed will list users and some of there basic information. By default, the users feed will be filtered to include users who speak my primary learning language.
- When I click on a user in the users feed, I will be brought to his or her profile.
## U: Update a Profile
As a registered and logged-in user, I want to be able to update my profile so that I can correct mistakes and keep my information up to date.
### Acceptance Criteria
- On my profile, there will be a button that says "Edit."
- I can click this button, and I will be brought to a form where I can upload a new profile picture and edit my birthday, country, time zone, and about section.
- At the bottom of the form, there will be a button that says "Submit." When clicked, it will submit the form.
- If I submit this form with invalid data, the form will remain, populated with my previous responses. I will receive one or more error messages explaining why the data is invalid (About section must be filled out).
- If I submit the form with valid data, I will be redirected to my profile page, which will reflect the changes I have made.
## D: Delete a Profile
As a registered and logged-in user, I want to be able to delete my profile so that it no longer appears in the users feed.
### Acceptance Criteria
- At the bottom of the edit profile form page, there will be a button that says "Delete Account."
- When I click this button, a modal will appear asking me if I'm sure I want to delete my account and warning me that this action cannot be undone. 
- If I click yes, my account and profile will be deleted, and I will be redirected to the landing page.
- If I click no, the modal will disappear.
# Languages
## C: Add a Language
As a registered and logged-in user, I want to be able to add a language to my profile, so that I can advertise to prospective conversation partners that I would like to practice speaking in this language.
### Acceptance Criteria
- When I am logged in and viewing my profile, I will see a button near my listed languages that says "Edit."
- When I click this button, a modal will appear that lists my languages and proficiency levels. Add the bottom of this form, there will be a button that reads "Add a language."
- When I click this button, two new fields will appear on the form, one for a language and one for a proficiency level. The button at the bottom of the form will now read "Save Changes." When clicked, this button will submit the form.
- If I submit the form with invalid data, the form will remain, populated with my previous responses, if any. I will receive one or more error messages explaining why the data is invalid (Please select a language, Please select a proficiency level).
- If I submit the form with valid data, the modal will close and I will see my changes reflected on my profile page.
## R: View Languages
As a user, I would like to see which languages another user speaks, so that I can decide if he or she would make a good conversation partner for me.
### Acceptance Criteria
- When I'm viewing another user's profile, I will be able to see which languages he or she speaks, along with his or her proficiency level in each language. They will be displayed below the user's username.
## U: Edit a Language
As a registered and logged-in user, I would like to be able to update one of my languages, so that I can increase my proficiency level as I learn and change which language is marked as primary.
### Acceptance Criteria
- When I am logged in and viewing my profile, I will see a button near my listed languages that says "Edit."
- When I click this button, a modal will appear that lists my languages and proficiency levels.
- I can click on the proficiency level of any previously added language and select a new proficiency level from a dropdown menu.
- I can also click a radio button next to the language to mark it as my primary learning language.
- If I make a change, there will be a button at the bottom of the form that says "Save Changes." When clicked, it will submit the form.
- The modal will close and I will see my changes reflected on my profile page.
## D: Remove a Language
As a registered and logged-in user, I would like to be able to remove a language from my profile so that I can indicate to other users that I am no longer interested in practicing that language.
### Acceptance Criteria
- When I am logged in and viewing my profile, I will see a button near my listed languages that says "Edit."
- When I click this button, a modal will appear that lists my languages and proficiency levels.
- Next to each previously added language, there will be a small garbage can icon, except for the language currently marked as primary, which can not be deleted. This is to ensure that every user has at least one native language and at least one learning language listed on his or her profile. 
- When I click the garbage can icon, a modal will appear that asks if I am sure I want to remove this language from my profile.
- At the bottom of the modal, there will be two buttons, one that says "No," and one that says "Yes."
- If I click no, no changes are made and the modal will close.
- If I click yes, the language will be removed from my languages and the confirmation modal will close. There will be a button at the bottom of the form that says "Save Changes." When clicked, the modal will close and I will see my changes reflected on my profile page.
# Messages
## C: Send a message
As a user, I want to be able to send a message to another user to introduce myself or make plans to have conversation practice.
### Acceptance Criteria
- When I'm viewing another user's profile, there will be a button that says, "Message." When I click this button, a modal will appear with a text area for my message and two buttons, one that says "Cancel" and one that says "Send." 
- Hitting cancel will close the modal.
- Hitting send will send my message to the other user.
## R: Read messages
As a user, I want to be able to read my messages so that I can respond.
### Acceptance Criteria
- In the user dropdown menu, there will be a menu item for messages.
- When I click this menu item, I will be brought to my inbox. On the left side of the screen, there will be a list of my conversations with other users.
- When I click on a conversation, the messages shared between me and the other user will be displayed in the pane on the right.
## D: Delete messages
As a user, I want to be able to delete messages so that I can keep my inbox clean.
### Acceptance Criteria
- When I click on a message, a small trash can icon will appear to the right of it.
- When I click on the trash can, the single message will be deleted on my end.
- When I hover over a conversation, a small trash can icon will appear.
- When I click on the trash can, a modal will appear asking me if I'm sure I want to delete the conversation.
- If I click yes, the conversation will be deleted from my inbox.
- If I click no, the modal will close and the conversation will not be deleted from my inbox.
# Search
## Search by Username
As a user, I want to be able to search for other users by username, so I can find specific conversation partners.
### Acceptance Criteria
- The users feed will display users based on my search criteria. At the top of the page, there will be a search bar. As I type, users will be filtered if their username matches what I type.
## Search by Language
As a user, I want to be able to search for other users by language, so I can find conversation partners who speak my target language.
### Acceptance Criteria
- The users feed will display users based on my search criteria. Near the top of the page, there will be a dropdown menu I can use to filter the results by language.
## Search by Availability
As a registered and logged-in user, I want to be able to search for other users by availability, so I can find conversation partners who are free when I'm free.
### Acceptance Criteria
- The users feed will display users based on my search criteria. When I am logged in, there will be a checkbox near the top of the page that, when clicked, will filter out any users who do not have overlapping availability.
# Users
## Sign Up
As a new user, I would like to be able to sign up for an account so I can use the app to meet conversation partners.
### Acceptance Criteria
- When I open the app, I will see a landing page with a description of the app and a button that says "Get Started."
- In the navigation bar at the top of the page, there will be a button that says "Sign Up."
- When I click either of these buttons, a modal will appear with a form that has fields for username, email, password, and password confirmation. At the bottom of the form there will be a button that says "Sign Up." When clicked, this button will submit the form. 
- If I submit this form with invalid data, the form will remain, populated with my previous responses, except for the password fields, which will now be empty. I will receive one or more error messages indicating why the data is invalid (Please provide a username, Please provide a password, Please confirm your password, Username is already in use, Username must be 20 characters or less, Passwords must match).
- If I submit the form with valid data, my new account will be created and I will be redirected to my new profile page.
## Log In
As a registered user, I want to be able to log in to my account so that I can use the app to meet conversation partners.
### Acceptance Criteria
- When I am logged out, the navigation bar will include a button for logging in.
- When I click this button, a modal will appear with a form that has two fields, one for my username or email, and one for my password.
- At the bottom of the form, there will be a button that says, "Log in." When I click this button, the form will be submitted.
- If I submit this form with invalid data, the form will remain, populated with my previous responses, except for the password field, which will now be empty. I will receive one or more error messages indicating why the data is invalid.
- If I submit this form with valid data, I will be logged in to my account and redirected to the home page of the app, which by default will list users that speak the language that is listed first on my profile among the languages I am currently learning.
## Log Out
As a registered and logged-in user, I want to be able to log out so that other people who have access to the device I'm using can't use my account.
### Acceptance criteria
- When I am logged in, the navigation bar will include a user icon. When this is clicked, a dropdown menu will appear.
- At the bottom of the dropdown menu, there will be an option to log out. When I click this option, I will be logged out of the app and redirected to the landing page.