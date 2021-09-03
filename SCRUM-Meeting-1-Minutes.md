**Date/Time:** 9/2/21 at 7:00 p.m. central time

**Meeting Adjourned:** 7:30 p.m.

**Present:** Jeff, Sean, Kate (over text communication), and Ron

**Communication Method:** Zoom

***

# Broad Discussion:
Jeff will handle the primary development of the back-end components.

Ron, Sean, Kate will assist with the front-end development.
````
All will assist with the SRS.

***
#Discussion on Meetings and Availability
Most folks in the group are very busy during the week (fulltime job, family, etc.). Sundays will like be the best option for longer meetings and planning for the week. 

For the coming week, we will meet on Sunday, 9/5/21, at 2:00 pm CDT. The rest will be spread throughout the week of 9/5/21. Specific day and times will be discussed on Sunday.

***

# Functionality/Requirements Discussion
We discussed the requirements listed in the project topic PDF (Project Topic.pdf on canvas). Besides the requirements listed in this document, the group had additional questions. Jeff reached out to the TA for answers to these questions. 
The group asked for details about the requirements early in the week. These were discussed during this SCRUM. 

*	Q: Does this need to be able to send/receive e-mails over the internet (SMPT), or is this an internal-only messaging system
A: Needs to be real e-mail
*	Q: Does the system need to support draft e-mails?
A: No
*	Q: Are we restricted to framework?
A: No, we can use any framework we would like (this was addressed during lab)
*	Q: Are we working with someone to elicit and document requirements or are we making them up as if there was a customer?
A: We are making them up. Confirmed by TA
*	Q: Do users need to be able to create their own accounts?
A: No user setup
*	Q: BCC/CC Support?
A: No

***

# Protocol Discussion
Should we use POP3 (Post office Protocol, v3) or IMAP (Internet Message Access Protocol. 
POP3 Messages are downloaded from the mail sever and then immediately deleted. This could allow for e-mails to be available offline, but this limits support on multiple devices in the future

IMAP – Messages are stored on a server and synchronized across multiple devices. Allows for multiple devices to simultaneously access messages. 

IMAP is being chosen as the used protocol so we do not need to worry about storing authentication information locally. 

