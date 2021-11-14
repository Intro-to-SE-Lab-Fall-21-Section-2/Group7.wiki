# User Story 1: User Login

## Priority: High
## Risk: Low
## Core Feature
## Story Points: 3
## Sub Stories: 
* User inputs username and password into t wo separate fields and either hits enter or clicks on a submission button for submission to access his/her emails.

## Task Breakdown:
* Create front-end user HTML login page containing inputs f or username and password with a submit button
* Develop code for link between login page and login/password reference
* Develop the functionality to redirect to inbox page after successful login
* Develop code for prompting the user with an wrong username/password
* Write the functionality for a redirect back to the homepage after wrong username/password entry

## Acceptance Test:
* If the user has an account, then the user must enter their first name, last name, email address, and password in the appropriate fields.
* The user must click the "Submit" button to be logged in and brought to their inbox.
* If the user puts in the wrong information, they will be brought back to the login page for another login attempt.

Status: Pass


***

# User Story 2: Inbox

## Priority: High
## Risk: High
## Core Feature
## Story Points: 5
## Sub Stories: 
* I want to see a listing of my emails sorted in chronological order on date received, new e-mails near the top. 
* I want to be able to easily distinguish which emails are read and unread. 
* I want to be able to access the email editor from this page.

## Task Breakdown:
* Create front-end user HTML interface for inbox with: page for displaying N (N integer number, TBD) number of emails in a list showing date sent, sender, and title of email
* Develop button to redirect to email editor
* Write a mechanism for logging out
* Develop code for hyperlinking to new page with entire email message

## Acceptance Test:
* A user must login successfully before obtaining access to their inbox.
* The inbox must have a list of emails, sorted in chronological order by date received in inbox.
* The user must be able to distinguish which emails have been read or unread.
* The user must be able to access the email editor from the inbox.

Status: Pass with exception; emails are not identified as read or unread.


***

# User Story 3: E-mail Editor

## Priority: High
## Risk: Medium
## Core Feature
## Story Points: 4
## Sub Stories: 
* I want to draft an email and send it to a specific email address.

## Task Breakdown:
* Create front-end user HTML interface for Email editor: text box for editing text, text box for editing receiver, and text box for editing title
* Create code for sending the email to the correct user over SMTP, function should work with the press of “send” button
○ Create functionality to check a receiver has been added to entered into the proper text box

## Acceptance Test:
* The user must be able to enter the email address of a single recipient.
* The user must be able to enter text into a subject field.
* The user must be able to enter text into a message field.
* The user must press a "Send" button to send the email to the specified recipient.
* If the user does not enter text into the recipient field, the user must be prompted to do so before sending the email.

Status: Pass


***

# User Story 4: Reply and Forward

## Priority: Medium
## Risk: Medium
## Core Feature
## Story Points: 3
## Sub Stories: 
* I want to reply to or forward emails that I have already received. 
* I want these emails to include the texts of the previous emails in the thread or chain. 
* I want to be able to edit these emails before sending, and specify additional and/or other recipient email addresses.

## Task Breakdown:
### Replies:
* Create mechanism within the email displaying page for replying that redirects the user to the editor, button click
* Create mechanism that copies the original message and pastes it to the messaging text box
* Develop the function that automatically adds the original sender to the receiver text box

### Forwarding
* Create mechanism within the email displaying page for forwarding that redirects the user to the editor without adding the original sender to the recipient, button click


## Acceptance Test:
* If the user has received an email, the user must be able to reply to that email and edit the message before sending.
* If the user has received an email, the user must be able to forward that email and edit the message before sending.
* Emails sent in reply to or as a forward of existing emails must include the text from the original email.
* The user must be able to reply or forward emails to recipient(s) other than the person who sent the original email.

Status: Pass with exception; the original message is not present in the reply or forwarded email.


***

# User Story 5: Logout

## Priority: High
## Risk: Low
## Core Feature
## Story Points: 2
## Sub Stories: 
* I want to be able to logout of my account easily, quickly, and securely without fear of unauthorized users accessing my emails after I do so.

## Task Breakdown:
* Create mechanism that disconnects the user from the email messaging service

## Acceptance Test:
* If the user presses the "Logout" button from the inbox, the user must be logged out and redirected to the login page. 

Status: Pass

***

# User Story 6: Delete an Email

## Priority: Medium
## Risk: Medium
## Core Feature
## Story Points: 2
## Sub Stories: 
* I want to be able to delete an email without fear of losing an email forever that was accidentally deleted.

## Task Breakdown:
* Create a "Trash" folder
* Incorporate functionality to move an email from the inbox to the "Trash" folder
* Create functionality to permanently remove an email from the "Trash" folder
* Create functionality to move an email from the "Trash" folder back to the inbox

## Acceptance Test:
* The user must be able to select an email and move it to the "Trash" folder.
* The user must be able to access the "Trash" folder once logged in.
* The user must be able to select an email in the "Trash" folder and permanently delete it from the account.
* The user must be able to select an email in the "Trash" folder and move it back to the inbox.

Status: Pass