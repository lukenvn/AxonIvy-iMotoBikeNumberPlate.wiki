## Introduction 
  This is a demonstration for simulate request-approve motorbike number plate system.
## Technologies
- jdk8
- AxonIvy
- Maven
- Junit
- JSF 

## Use Cases
### 1. Request a new motorbike number plate
* Actor: Everyone
* Scenario: 
    As a user, They want to request a new number plate for my motorbike. The user must be older than 18 years old.After filling out all the require information such as full name, ID, type of motorbike, they will have a chance to hit "Generate" button to get a random number plate with pattern 99X9-999.99, after the number show up on the screen the user can not modify any information. They will use the "Submit" button for creating a request for the one who has **policemen** role.

### 2. Approval for new motorbike number plate
* Actor: Policemen
* Scenario: 
   A user who has **policemen** role after login will see the tasks(this task only show up for policemen role) which have been submitted by the user. After clicking on the task from tasklist page, the **policemen**  will have to decide **approve** or **reject** the request motorbike number plate. If the user has inputted the email address, a new email will be sent to the user When the policemen approve or reject the request, the status of the email will be notified for the policemen  

## Acceptance Tests 

### 1. Generate Number Plate 
* Description: Trying to request a number plate without input any field which is required.  
* Test Type: Negative
* Precondition: 
   - There is no task in task list page relates to requesting motorbike number plate demo.
   - A user after login and navigate to the request URL.
* Input definition:
 1. A user log in with of any role
 2. the use navigate to this link: TBD
 3. User hit the Generate Button without filled any information
* Output definition:
  The error message will be shown below every requires field.


### 2. Generate Number Plate for the one who is not an adult. 
* Description: Trying to request a number plate for a person who is younger than 18 years old.
* Test Type: Negative
* Precondition: No
* Input definition:
 1. A user log in with of any role
 2. The use navigates to this link: TBD
 4. The user fills out all the require field and the birthday field with value = --/--/1998
 3. User hit the Generate Button.
* Output definition:
  The error message **You are not allowed to make a request** show up below "age" field.

### 3. Changing Infor after generating Number Plate. 
* Description: Trying to change the info after generating success number plate. 
* Test Type: Negative
* Precondition: No
* Input definition:
 1. A user log in with of any role
 2. The user navigates to this link: TBD
 3. The user fills out all the require field and the birthday value before --/--/1997
 4. User hit the Generate Button.
 5. Number plate and "Submit" button show up on screen.
 6. User tries to edit of any field.
* Output definition:
  There is no value change

### 4. Request Number plate. 
* Description: Trying to submit a request after generating success number plate. 
* Test Type: Positive
* Precondition: 
* Input definition:
 1. A user log in with of any role
 2. The use navigates to this link: TBD
 3. The user fills out all the require field and the birthday value before --/--/1997
 4. User hit the Generate Button.
 5. Number plate and "Submit" button show up on screen.
 6. User hit the summit button.
 7. User hit "Yes" button on confirm dialog.
* Output definition:
  User will be redirected TaskList page


### 4. Non-Policemen Approve Request 
* Description: A user who has not policemen role try to approve a number plate request. 
* Test Type: Negative
* Precondition: 
  - There is at least one number plate request has been successfully submitted to policemen. 
* Input definition:
 1. A user who has Anonymous role login.
 2. The user navigates to taskList page.
* Output definition: 
  There is no number plate task show up on the tasklist page.

### 5. Number Plate Requests show up for Policemen. 
* Description: A user who has policemen role try to approve a number plate request. 
* Test Type: Positive
* Precondition: 
  - There is at least one number plate request has been successfully submitted to policemen. 
* Input definition:
 1. A user who has Anonymous role login.
 2. The user navigates to taskList page.
* Output definition: 
  The tasks show up at the tasklist pages.


### 6. Policemen Approve Number Plate Requests. 
* Description: A user who has policemen role success approve a number plate request. 
* Test Type: Positive
* Precondition: 
  - There is at least one number plate request(has inputted email field) has been successfully submitted to policemen. 
* Input definition:
 1. A user who has Policemen role login.
 2. The user navigates to taskList page.
 3. The user picks up a number plate request from tasklist page.
 4. User hit the "approve" button and "yes" on confirming dialog.
* Output definition: 
  Success message shows up on the screen. 


### 7. Policemen's Approve Number Plate Requests(without email). TBD
* Description: A user who has policemen role receive an error message after approving a number plate request. 
* Test Type: Negative
* Precondition: 
  - There is at least one number plate request(has not inputted email field) has been successfully submitted to policemen. 
* Input definition:
 1. A user who has Anonymous role login.
 2. The user navigates to taskList page.
 3. The user picks up a number plate request from tasklist page.
 4. User hit the "approve" button and "yes" on confirming dialog.
* Output definition: 
  Error message shows up on the screen 
### 8. The request number deleted after Police rejected/approved
* Description: The request which is rejected/approved by Policemen no longer show up on the tasklist page. 
* Test Type: Positive
* Precondition: 
  - There is at least one number plate request has been successfully submitted to policemen. 
* Input definition:
 1. A user who has Anonymous role login.
 2. The user navigates to taskList page.
 3. The user picks up a number plate request from tasklist page.
 4. User hit the "approve" button and "yes" on confirming dialog.
 5. Navigate to the tasklist page.
* Output definition: 
  The request no longer showed up on tasklist page.

### 9. Receive inform approved email after Policemen's approve request.
* Description: A user after request a new number plate receive an informed email confirm the request has been approved. 
* Test Type: Positive
* Precondition: 
  - There is at least one number plate request(has inputted email field with value = ) has been successfully submitted to policemen. 
* Input definition:
 1. A user who has Anonymous role login.
 2. The user navigates to taskList page.
 3. The user picks up a number plate request from task list page.
 4. User hit the "approve" button and "yes" on confirming dialog.
 5. Navigate to ... and log in with email = 
* Output definition: 
   Receive and email with content: 
  Your [information about requet] for new number 99X9-999.99 has been **APPROVED** by Police.


### 10. Receive inform rejected email after Policemen approve a request.
* Description: A user after request a new number plate receive an informed email confirm the request has been approved. 
* Test Type: Positive
* Precondition: 
  - There is at least one number plate request(has inputted email field with value = ) has been successfully submitted to policemen. 
* Input definition:
 1. A user who has Anonymous role login.
 2. The user navigates to taskList page.
 3. The user picks up a number plate request from task list page.
 4. User hit the "reject" button and "yes" on confirming dialog.
 5. Navigate to ... and log in with email = 
* Output definition: 
   Receive and email with content: 
  Your [information about requet] for new number 99X9-999.99 has been **REJECTED** by Police.





