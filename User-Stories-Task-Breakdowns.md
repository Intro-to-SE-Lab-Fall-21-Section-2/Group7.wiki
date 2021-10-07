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

*TBD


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

*TBD

***

# User Story 2: E-mail Editor

## Priority: High
## Risk: Medium
## Core Feature
## Story Points: 4
## Sub Stories: 
* I want to draft an email and send it to a specific email address.

## Task Breakdown:
* Create front-end user HTML interface for Email editor: text box for editing text, text box for editing receiver, and text box for editing title
* Create code for sending the email to the correct user over SMTP, function should work with the press of “send” button
○ Create functionality t o check a receiver has been added to entered into the proper text box

## Acceptance Test:

*TBD

***

# User Story 3: Reply and Forward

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
*Create mechanism within the email displaying page for replying that redirects the user to the editor, button click
* Create mechanism that copies the original message and pastes it to the messaging text box
* Develop the function that automatically adds the original sender to the receiver text box

### Forwarding
* Create mechanism within the email displaying page for forwarding that redirects the user to the editor without adding the original sender to the recipient, button click


## Acceptance Test:

*TBD

# User Story 3: Reply and Forward

## Priority: High
## Risk: Low
## Core Feature
## Story Points: 2
## Sub Stories: 
* I want to be able to logout of my account easily, quickly, and securely without fear of unauthorized users accessing my emails after I do so.

## Task Breakdown:
* Create mechanism that disconnects the user from the email messaging service

## Acceptance Test:

*TBD