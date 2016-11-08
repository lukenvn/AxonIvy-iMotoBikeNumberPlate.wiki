## Introduction 
  This is an demonstration for simulate request-approve motobike number plate system.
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
    As a user, They want to request a new number plate for my motorbike. The user must be older than 18 years old.After filling out all the require infomation such as full name, ID, type of motorbike, they will have a chance to hit "Generate" button to get a random number plate with pattern 99X9-999.99, after the number show up on the screen the user can not modify any information. They will use the "Submit" button for create a request for the one who has **policement** role.

### 2. Approval for new motorbike number plate
* Actor: Policement
* Scenarior: 
   A user who has **policement** role affer login will see the tasks(this task only show up for policement role) which has been submited by the user. After clicking to the task from tasklist page, the **policement**  will have to decide **approve** or **reject** the request motorbike number plate. If the user has inputed the email address, a new email will be send to the user When the policement approve or reject the request, the status of the email will be notify for the policement  

## Acceptance Tests 

### 1. Generate Number Plate 
* Description: Trying to request a number plate without input any field which are required.  
* Test Type: Negative
* Precondition: 
   - There are no task in task list page relate to request mobike number plate demo.
   - A user after login and navigate to the request url.
* Input definition:
 1. A user log in with of any role
 2. the use navigate to this link: tbd
 3. User hit the Generate Button without filled any information
* Output definition:
  The error message will be show below every require field.


### 2. Generate Number Plate for the one who are not an adult. 
* Description: Trying to request a number plate for a person who are younger than 18 years old.
* Test Type: Negative
* Precondition: No
* Input definition:
 1. A user log in with of any role
 2. The use navigate to this link: tbd
 4. The user fill out all the require field and the birthday field with value = --/--/1998
 3. User hit the Generate Button.
* Output definition:
  The error message **You are not allowed to make a request** show up below "age" field.

### 3. Changing Infor after generate Number Plate . 
* Description: Trying to change infor after generate success number plate. 
* Test Type: Negative
* Precondition: No
* Input definition:
 1. A user log in with of any role
 2. The use navigate to this link: tbd
 3. The user fill out all the require field and the birthday value before --/--/1997
 4. User hit the Generate Button.
 5. Number plate and "Submit" button show up on screen.
 6. User try to edit of any field.
* Output definition:
  There are no value change

### 4. Request Number plate. 
* Description: Trying to submit request after generate success number plate. 
* Test Type: Positive
* Precondition: 
* Input definition:
 1. A user log in with of any role
 2. The use navigate to this link: tbd
 3. The user fill out all the require field and the birthday value before --/--/1997
 4. User hit the Generate Button.
 5. Number plate and "Submit" button show up on screen.
 6. User hit the summit button.
 7. User hit "Yes" button on confirm dialog.
* Output definition:
  User will be redirect TaskList page


### 4. Non-Policement Aprrove Request 
* Description: A user who has not policement role try to approve a number plate request. 
* Test Type: Negative
* Precondition: 
  - There are at least one number plate request has been successful submited to policements. 
* Input definition:
 - A user who has Annoymous role login.
 - User navigate to taskList page.
* Output definition: 
  There are no number plate task show up on the tasklist page.

### 5. Number Plate Requests show up for Policement. 
* Description: A user who has policement role try to approve an number plate request. 
* Test Type: Positive
* Precondition: 
  - There are at least one number plate request has been successful submited to policements. 
* Input definition:
 - A user who has Annoymous role login.
 - User navigate to taskList page.
* Output definition: 
  The tasks show up at the tasklist pages.


### 6. Policements Approve Number Plate Requests. 
* Description: A user who has policement role success approve a number plate request. 
* Test Type: Positive
* Precondition: 
  - There are at least one number plate request(has inputed email field) has been successful submited to policements. 
* Input definition:
 - A user who has Policement role login.
 - User navigate to taskList page.
 - User pick up a number plate request from tasklist page.
 - User hit the "approve" button and "yes" on confirm dialog.
* Output definition: 
  Success message show up on the screen. 


### 7. Policements Approve Number Plate Requests(without email). TBD
* Description: A user who has policement role receive a error message after approve a number plate request. 
* Test Type: Negative
* Precondition: 
  - There are at least one number plate request(has not inputed email field) has been successful submited to policements. 
* Input definition:
 - A user who has Annoymous role login.
 - User navigate to taskList page.
 - User pick up a number plate request from tasklist page.
 - User hit the "approve" button and "yes" on confirm dialog.
* Output definition: 
  Error message show up on the screen 
### 8. The request number deleted after Police rejected/approved
* Description: The request which are rejected/approved by Policement no longer show up on the tasklist page. 
* Test Type: Positive
* Precondition: 
  - There are at least one number plate request has been successful submited to policements. 
* Input definition:
 - A user who has Annoymous role login.
 - User navigate to taskList page.
 - User pick up a number plate request from tasklist page.
 - User hit the "approve" button and "yes" on confirm dialog.
 - Redirect to the tasklist page.
* Output definition: 
  The request no longer showed up on tasklist page.

### 9. Receive inform approved email after Policements approve request.
* Description: A user after request a new number plate receive a inform email confirm the request has been approved. 
* Test Type: Positive
* Precondition: 
  - There are at least one number plate request(has inputed email field with value = ) has been successful submited to policements. 
* Input definition:
 - A user who has Annoymous role login.
 - User navigate to taskList page.
 - User pick up a number plate request from tasklist page.
 - User hit the "approve" button and "yes" on confirm dialog.
 - Navigate to ... and login with email = 
* Output definition: 
   Receive and email with content: 
  Your [information about requet] for new number 99X9-999.99 has been **APRROVED** by Police.


### 10. Receive inform rejected email after Policements approve request.
* Description: A user after request a new number plate receive a inform email confirm the request has been approved. 
* Test Type: Positive
* Precondition: 
  - There are at least one number plate request(has inputed email field with value = ) has been successful submited to policements. 
* Input definition:
 - A user who has Annoymous role login.
 - User navigate to taskList page.
 - User pick up a number plate request from tasklist page.
 - User hit the "reject" button and "yes" on confirm dialog.
 - Navigate to ... and login with email = 
* Output definition: 
   Receive and email with content: 
  Your [information about requet] for new number 99X9-999.99 has been **REJECTED** by Police.





