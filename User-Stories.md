# Users
## Sign Up
As a new user, I would like to be able to sign up for an account so I can use the app to meet conversation partners.
### Acceptance Criteria
- When I open the app, I will see a landing page with a description of the app and a button that says "Get Started."
- In the navigation bar at the top of the page, there will be a button that says "Sign Up."
- When I click either of these buttons, a modal will appear with a form that has fields for username, email, password, and password confirmation. At the bottom of the form there will be a button that says "Sign Up." When clicked, this button will submit the form. 
- If I submit this form with invalid data, the form will remain, populated with my previous responses, except for the password fields, which will now be empty. I will receive one or more error messages indicating why the data is invalid.
- If I submit this form with valid data, the modal will render a second form asking for additional information. This form will ask me about my native language, which language I am currently learning and my proficiency level in that language, my country of residence, and time zone. There will be a short message indicating that I will be able to add additional languages later. At the bottom of this form, there will be a button that says "Continue." When clicked, this button will submit the form.
- If I submit this form with invalid data, the form will remain, populated with my previous responses. I will receive one or more error messages explaining why the data is invalid.
- If I submit this form with valid data, the modal will render a third form asking for additional information. On this form, there will be a field in which I can enter my birthday, a checkbox indicating whether or not I would like my age displayed on my profile, and a text area where I can enter a brief paragraph introducing myself to prospective conversation partners. A button at the bottom of the form will read "Submit." When I click this button, the form will be submitted. 
- Underneath the submit button, there will be a link that reads "Skip this step." When I click this link, I will be brought to the final form in the sign-up process.
- If I submit the third form with invalid data, the form will remain, populated with my previous responses. I will receive one or more error messages explaining why the data is invalid.
- If I submit the form with valid data, I will be brought to the fourth and final form of the sign up process. Here I will have the opportunity to add a profile image. At the bottom of this form, there will be a button that says "Submit." When I click this button, the form will be submitted.
- Underneath the submit button, there will be a link that reads "Skip this step." When I click this link, my new account will be created and I will be redirected to my new profile page.
- If I submit the fourth form with invalid data, the form will remain, populated with my previous responses. I will receive one or more error messages explaining why the data is invalid.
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
# Languages
## Add a Language
As a registered and logged-in user, I want to be able to add a language to my profile, so that I can advertise to prospective conversation partners that I would like to practice speaking in this language.
### Acceptance Criteria
- When I am logged in and viewing my profile, I will see a button near my listed languages that says "Update languages."
- When I click this button, a modal will appear that lists my languages and proficiency levels. Add the bottom of this form, there will be a button that reads "Add a language."
- When I click this button, two new fields will appear on the form, one for a language and one for a proficiency level. The button at the bottom of the form will now read "Save Changes." When clicked, this button will submit the form.
- If I submit the form with invalid data, the form will remain, populated with my previous responses. I will receive one or more error messages explaining why the data is invalid.
- If I submit the form with valid data, the modal will close and I will see my changes reflected on my profile page.
## View Languages
As a user, I would like to see which languages another user speaks, so that I can decide if he or she would make a good conversation partner for me.
### Acceptance Criteria
- When I'm viewing another user's profile, I will be able to see which languages he or she speaks, along with his or her proficiency level in each language. They will be displayed below the user's basic information.
## Update a Language
As a registered and logged-in user, I would like to be able to update one of my languages, so that I can increase my proficiency level as I learn.
### Acceptance Criteria
- When I am logged in and viewing my profile, I will see a button near my listed languages that says "Update languages."
- When I click this button, a modal will appear that lists my languages and proficiency levels.
- I can click on the proficiency level of any previously added language and select a new proficiency level from a dropdown menu.
- If I make a change, there will be a button at the bottom of the form that says "Save Changes." When clicked, it will submit the form.
- If I submit the form with invalid data, the form will remain, populated with my previous responses. I will receive one or more error messages explaining why the data is invalid.
- If I submit the form with valid data, the modal will close and I will see my changes reflected on my profile page.
## Remove a Language
As a registered and logged-in user, I would like to be able to remove a language from my profile so that I can indicate to other users that I am no longer interested in practicing that language.
### Acceptance Criteria
- When I am logged in and viewing my profile, I will see a button near my listed languages that says "Update languages."
- When I click this button, a modal will appear that lists my languages and proficiency levels.
- Next to each previously added language, there will be a small garbage can icon. When clicked, this will open a modal that asks if I am sure I want to remove this language from my profile.
- At the bottom of the modal, there will be two buttons, one that says "Cancel," and one that says "Confirm."
- If I click the cancel button, no changes are made and the modals will close.
- If I click the confirm button, the language will be removed from my languages and the confirmation modal will close. There will be a button at the bottom of the form that says "Save Changes." When clicked, the modal will close and I will see my changes reflected on my profile page.
# Conversations
## Request a Conversation
As a registered and logged-in user, I want to be able to invite another user to have a conversation with me so that I can practice my speaking skills in a target language.
### Acceptance Criteria
- When I am logged in and viewing another user's profile, I will see a button near the top of the page that says "Schedule a call." When I click this button, a modal will appear showing a calendar for the current week. The calendar will display the user's availability for the week.
- At the top of the calendar, there will be a prompt that says "Select a time slot." There will be back and forward arrows that allow me to view future weeks, as well. When I am on viewing the current week, the back arrow will be grayed out.
- Below the calendar, there will be a button that says "Suggest another time." When I click this button, the modal will render a form with a date input, as well as inputs for start time and duration. At the bottom of this form, there will be a button that says "Suggest." When clicked, it will submit the form.
- If I submit the form with invalid data, the form will remain, populated with my previous responses. I will receive one or more error explaining why the data is invalid.
- If I submit the form with valid data, the modal will render the next form.
- If I select an available time slot from the users calendar, the modal will render a form asking for a start time during that time slot and a duration. At the bottom of this form, there will be two buttons, one that says "Back" and on that says "Next." When I click the back button, I will return to the previous form. When I click the next button, the current form will be submitted.
- If I submit the form with invalid data, I the form will remain, populated with my previous responses. I will receive one or more error explaining why the data is invalid.
- If I submit the form with valid data, the modal will render the next form.
- The next form will ask me to select a language from the user's listed languages, select a communication tool, and enter a brief message. At the bottom of this form, there will be two buttons, one that says "Back" and on that says "Next." When I click the back button, I will return to the previous form. When I click the next button, the current form will be submitted.
- If I submit the form with invalid data, I the form will remain, populated with my previous responses. I will receive one or more error explaining why the data is invalid.
- If I submit the form with valid data, the modal will render a confirmation page that lists the details of my new conversation request. At the bottom of the modal, there will be two buttons, one that says "Back" and one that says "Confirm." When I click the back button, I will return to the previous form. When I click the confirm button, the current form will be submitted.
- If I submit the form with invalid data, the form will remain, populated with my previous responses. I will receive one or more error explaining why the data is invalid.
- If I submit the form with valid data, I will receive a message indicating that my invitation has been sent, and I will be able to close the modal.
## Accept a Conversation
As a registered and logged-in user, I want to be able to accept conversation requests other users have sent me so that I can practice my speaking skills with them.
### Acceptance Criteria
- When I am registered and logged in, I will be able to view my invitations. When I click on an invitation, I will see its a modal displaying its details, like date, start time, duration, language, communication tool, and message. At the bottom of the modal, there will be three buttons, on that says "Accept," one that says "Decline," and one that says "Suggest Changes."
- When I click the accept button, the conversation will be added to my calendar.
## Decline a Conversation
As a registered and logged-in user, I want to be able to decline conversation requests other users have sent me so that I can notify them that I am not available or do not want to speak with them.
### Acceptance Criteria
- When I am registered and logged in, I will be able to view my invitations. When I click on an invitation, I will see its a modal displaying its details, like date, start time, duration, language, communication tool, and message. At the bottom of the modal, there will be three buttons, on that says "Accept," one that says "Decline," and one that says "Suggest Changes."
- When I click the decline button, the modal will render a confirmation page that asks if I'm sure I want to decline. At the bottom of the modal, there will be two buttons, one that says "Back" and one that says "Confirm." When I click the back button, I will return to the previous form. When I click the confirm button, the current form will be submitted, and the conversation request will disappear from my invitations.
## Suggest Changes to a Conversation
As a registered and logged-in user, I want to be able to suggest changes to conversation requests other users have sent me so that I can notify them that I am interested in talking to them, but I want to make some changes.
### Acceptance Criteria
- When I am registered and logged in, I will be able to view my invitations. When I click on an invitation, I will see its a modal displaying its details, like date, start time, duration, language, communication tool, and message. At the bottom of the modal, there will be three buttons, on that says "Accept," one that says "Decline," and one that says "Suggest Changes."
- When I click the select changes button, the modal will render a form where I can change the date, time, language spoken, or communication tool. At the bottom of the form, there will be two buttons, one that says "Cancel" and one that says "Submit." The cancel button will return me to the previous page and the submit button will submit the form.
- If I submit the form with invalid data, the form will remain, populated with my previous responses. I will receive one or more error explaining why the data is invalid.
- If I submit the form with valid data, I will receive a message indicating that other user has been asked to approve my suggested changes.
## View Conversations
As a registered and logged-in user, I want to be able to view the details my conversations, past and future, so that I can verify the associated information.
### Acceptance Criteria
- When I am logged in, I can view past and future conversations in a list view, as well as on my calendar. When I click on a conversation, a modal will appear displaying its details.
## Cancel a Conversation
As a registered and logged-in user, I want to be able to cancel a previously scheduled conversation, so that I can notify my partner that I am no longer available or interested.
### Acceptance Criteria
- When I am logged in, I can view scheduled conversations in a list view, as well as on my calendar. When I click on a conversation, a modal will appear displaying its details. At the bottom of the modal, there will be a button that says "Cancel Call."
- When I click this button, the modal will render a confirmation page asking me if I'm sure I want to cancel. If I click "No," I will be returned to the conversation's details page. If I click "Yes," the conversation will be removed from my calendar, and my partner will be notified.
# Time Slots
## Add a Time Slot
As a registered and logged-in user, I want to be able to add a time slot to my calendar, so that other users will know I am available during that time.
### Acceptance Criteria
- When I am logged in, I can view my availability on my profile, as well as on my calendar. In both places, there will be a button that says, "Add Availability." When I click this button on my profile, will be redirected to the calendar view. When I click this button on the calendar view, a modal will appear.
- The modal will contain a form with a date input, as well as inputs for start time and duration. At the bottom of this form, there will be a button that says "Submit." When clicked, it will submit the form.
- If I submit the form with invalid data, the form will remain, populated with my previous responses. I will receive one or more error explaining why the data is invalid.
- If I submit the form with valid data, the new time slot will be added to my calendar.
## View Time Slots
As a user, I want to be able to view another user's available time slots, so I can see if our schedules will line up to enable conversations.
### Acceptance Criteria
- When I'm viewing another user's profile, I will be able to see a calendar that displays their availability for the week. There will be back and forward buttons allowing me to view future weeks, as well. When I'm viewing the current week, the back arrow will be grayed out.
## Edit Time Slots
As a registered and logged-in user, I want to be able to edit a time slot on my calendar, so that I can change the duration.
### Acceptance Criteria
- When I am logged in, I can view my availability on my profile, as well as on my calendar. When I click on a time slot, a modal will appear displaying its details. At the bottom there will be two buttons, one that says "Edit" and one that says "Remove."
- When I click the edit button, the modal will render a form that will allow me to change the duration of the time slot.
- If I submit this form with invalid data, the form will remain, populated with my previous responses. I will receive one or more error explaining why the data is invalid.
- If I submit this form with valid data, the time slot will be updated and my calendar will reflect the changes I made.
## Remove Time Slots
As a registered and logged-in user, I want to be able to remove a time slot from my calendar, so that I can indicate I am no longer available at the time in question.
### Acceptance Criteria
- When I am logged in, I can view my availability on my profile, as well as on my calendar. When I click on a time slot, a modal will appear displaying its details. At the bottom there will be two buttons, one that says "Edit" and one that says "Remove."
- When I click the remove button, the time slot will be deleted and my calendar will reflect the changes I made.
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