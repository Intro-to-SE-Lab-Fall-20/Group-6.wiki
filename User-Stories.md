# User Story: Composing Email

As a SEECMAIL user I want to have the ability to compose Emails and the ability to send Emails.

## Priority: High
## Risk: High
## Core Feature
## Story Points: 5

## Sub Stories: 
* As a SEECMAIL user I should be able to compose an Email.
* As a SEECMAIL user I should be able to send an Email that I have written.
* As a SEECMAIL user I should be able to enter a recipient name, Email subject, and message.

## Task Breakdown
* Create icon for composing an Email.
* Create text boxes for recipient Email, subject, and message.
* Create button functions to compose Email.
* Create button functions to send Email.
* Link functions to database.

# User Story: Searching and Forwarding Emails

As a SEECMAIL user, I want to be able to search my emails and forward emails.

## Priority: Medium

## Risk: Medium

## Additional Feature

## Story Points: 9

## Sub Stories:
* As a SEECMAIL user, I should be able to search my previously received emails from the homepage.
* As a SEECMAIL user, I should be able to select and forward one of the previously received emails from the homepage.

## Task Breakdown:
* Create a text box in the homepage labeled as search
* Create a button labeled search to submit the search from the homepage
* Search the database for their emails containing the search term
* Display the emails that have the search term on the homepage after the search
* Display a notification if the database returns no messages containing the search term
* Develop a button that allows you to cancel the search and see all emails in the homepage
* Develop a button that says forward on the email when it is opened
* Give the user the ability to enter a forwarding email address into a designated To: area
* Develop a send button that will forward the email to the provided email address

# User Story: Login / Logout

As a SEEC-mail user, I would like to ability to login and logout with ease. 

## Priority: High 

## Risk: High

## Core Feature

## Story Points: 7

## Sub Stories:

* As a SEEC-mail user I would like the ability to create a new user login with a new user button. 
* As a SEEC-mail user I would like to have a clear login and logout button for ease of use.
* As a SEEC-mail user I would like to have the user login to be saved so i can use it again.

## Task Breakdown:

* Create Icon for login, logout, and New User.
* Create button function for new user.
* Create button function for Login / Logout.
* Link functions to UserLogin Database.
* Make the UserLogin Database encrypted.

## Acceptance Test:
1. If the user searches for a term, then only the emails with the search term will be displayed on the homepage
2. If the user clears the search, then the all of the previously received emails will be displayed on the homepage
3. If the user forwards the email, then the client will forward the email to the provided email address

<h1>User Story: Creating File Attachments</h1>
As a SEECMAIL user, I want to have the option to send files as attachments to the recipient.
<h2> Priority: High </h2>
<h2> Risk: Medium </h2>
<h2> Additional Feature </h2>
<h2> Story Points: 5 </h2>
<h2> Sub Stories: </h2>
<ul>
<li> As a SEECMAIL user, I should be able to send an attachment</li>
<li> As a SEECMAIL user, I should have the ability to add several files to the email </li>
</ul>
<h2> Task Breakdown </h2>
<ul>
<li> Create an icon to open the files that wanted to be attached in the email</li>
<li> Create button function to submit the files attachments into the email </li>
</ul>