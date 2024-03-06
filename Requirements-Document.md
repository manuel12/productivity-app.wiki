# Productivity App Requirements Document

## Introduction
The Productivity App is a web-based application designed to enhance users' productivity by providing a comprehensive platform for managing tasks, setting daily goals, recording learnings, and sharing insights through a blog section. This document outlines the functional and non-functional requirements of the application based on the provided overview.

## Functional Requirements

### Authentication Section

**Login User**

_Component requirements_

LoginPage
- Shall display the login form.
- Shall display the site logo.

LoginForm
- Shall display a 'You need to login to continue.' text.
- Shall display an email input.
- Shall display an password input
- Shall display a 'Remember Me' button.
- Shall display a 'LOGIN' button.
- Shall display a 'CREATE ACCOUNT' button.
- Shall have focus set on then email field.
- Shall display a password input field of type password.
 
_Functional requirements_

Positive Requirements

- The app shall refirect to login page when user is not logged in.
- The app shall allow the user to login with valid credentials.
- The app shall display a success message on login success.
- The app shall allow the user to check a 'Remember Me' checkbox and have his email pre-written on the email input on next visit.
- The app shall not display the user's email on the email field when "Remember Me" checkbox isn not checked.
- The app shall redirect to the 'Register User' form when CREATE ACCOUNT button is clicked.

Negative Requirements

- The app shall not allow the user to login with invalid credentials.
- The app shall display an alert message when either email or password are invalid.
- The app shall display error label 'Email address not registered.' when submitting an unregistered email.
- The app shall display error label 'An email address is required.' when submitting an empty email address.
- The app shall display error label 'A password is required.' when submitting an empty password.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#login-user)

**Register User**

_Component requirements_

RegisterPage
- Shall display the site logo.
- Shall display the register form.

RegisterForm
- Shall display an username input.
- Shall display an email input.
- Shall display an password input.
- Shall display an password confirmation input.
- Shall display a 'REGISTER' button.
- Shall have focus set on then username field.
- Shall display a password input field of type password.
- Shall display a password confirmation input field of type password.
- Shall display a 'Already have an account? Login here!' link that redirects to login page.

_Functional requirements_

Positive Requirements

- The app shall allow the user to register with valid credentials.
- The app shall display a success message on register success.

Negative Requirements

- The app shall not allow user to register with existing credentials.
- The app shall display an alert message when username, email, password or password confirmation are invalid.
- The app shall display error label 'A username is required.' when submitting empty username.
- The app shall display error label 'A email address is required.' when submitting empty email address.
- The app shall display error label 'Email address is invalid.' when submitting an invalid email address.
- The app shall display error label 'A password is required.' submitting empty password.
- The app shall display error label 'Password is invalid.' when submitting an invalid password .
- The app shall display error label 'A password confirmation is required.' when submitting empty password confirmation.
- The app shall display error label 'Passwords do not match.' when submitting incorrect password confirmation
- The app shall display error label 'password must be at least 8 characters' when submitting a password without at least 8 characters.
- The app shall display error label 'password must contain at least 1 uppercase character' when submitting a password without at least 1 uppercase character.
- The app shall display error label 'password must contain at least 1 lowercase character' when submitting a
  password without at least 1 lowercase character.
- The app shall display error label 'password must contain at least 1 number character' when submitting a password without at least 1 number character.
- The app shall display error label 'password must contain at least 1 special character' when submitting a password without at least 1 special character.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#register-user)

### Todo Section

_Component requirements_

TodoPage
- Shall display h1 heading with the text "To Dos".

TodoStatistics
- Shall display first statistics block with the text "Completed todos:".
- Shall display second statistics block with the text "Avg daily completed todos:".
- Shall display third statistics block with the text "Percentage difference:".

TodoList
- Shall display input with placeholder text "Add new todos...".
- Shall display button with the text "Add Todo".


#### **Add Todo:** 
Positive Requirements
- The app shall allow to add a todo by writing on input and clicking on a "Add todo" button.
- The app shall allow to add a todo by writing on input and pressing enter key.
- The app shall display added todos correctly on the list.
- The app shall persist todos after page reload.

Negative Requirements
- The app shall not allow to add a todo with more than 40 characters.
- The app shall display an error label "Todos cannot be more than 40 characters" when exceeding that amount.
- The app shall not allow to add a todo when leaving input field empty.
- The app shall display an error label indicating "Todos cannot be less than 3 characters" when falling below that amount.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#add-todo)

#### **Edit Todo:** 
Positive Requirements
- The app shall allow to edit a todo.
- The app shall persist edited todos after page reload.

Negative Requirements
- The app shall now allow to edit a todo so it has more than 40 characters.
- The app shall display an error label "Todo cannot contain more than 40 characters" when edited todo exceeds that amount.
- The app shall not allow to edit a todo so it has less than 3 characters.
- The app shall display an error label "Todo cannot contain less than 3 characters" when edited todo falls below that amount.


[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#edit-todo)

#### **Delete Todo:**
Positive Requirements
- The app shall allow to delete a todo and remove it from the list.
Negative Requirements
- The app shall not show deleted todos after page reload.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#delete-todo)

#### **Mark Todo as Complete:** 
Positive Requirements
- The app shall allow to mark a todo as complete.
- The app shall allow to move the completed todo to the completed todos list.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#mark-todo-as-complete)

#### **Reorder Todos:** 
Positive Requirements
- The app shall allow to reorder todos by dragging them up and down.
- The app shall persist reordered todos order after page reload.
- The app shall allow to edit reordered todos.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#reorder-todos) 

#### **Todo Statistics Display:** 
Positive Requirements
- The app shall display the number of completed todos for the day.
- The app shall display the average number of completed todos per day.
- The app shall display the percentage increase/decrease indicator for completed todos.

Negative Requirements
- The app shall display 0 as the number of completed todos today when user sets todos as complete and then sets them as uncomplete.
- The app shall display 0 as the number of average daily completed todos today when user sets todos as complete and then sets them as uncomplete.
- The app shall display 0% as the number of percentage difference when user sets todos as complete and then sets them as uncomplete.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#todo-statistics-display) 

#### **Tabs:** 
Positive Requirements
- The app shall display 3 tabs above the todos list: All, Completed, Uncompleted.
- The app shall by default have All tab active.
- The app shall by default display all existing todos.
- The app shall allow display all todos when user clicks on the All tab.
- The app shall allow display only completed todos when user clicks on the Completed tab.
- The app shall allow display only uncomplete todos when user clicks on the Uncomplete tab.
- The app shall only have 1 active tab at any moment.
- The app shall have as active tab the last tab clicked.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#tabs) 

### Dailies Section

**Daily Todos Management** 
#### **Add Daily Todo:** 
Positive Requirements
- The app shall allow to add a daily by writing on input and clicking the "Add daily" button.
- The app shall allow to add a daily by writing on input and pressing enter key.
- The app shall display the daily correctly on the list.
- The app shall persist added dailies after page reload.
Negative Requirements
- The app shall not add dailies with more than 40 characters.
- The app shall not add dailies when leaving the input empty.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#add-daily-todo)

#### **Edit Daily Todo:** 
Positive Requirements
- The app shall allow to edit an existing daily.
- The app shall persist edited dailies after page reload.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#edit-daily-todo)

#### **Delete Daily Todo:** 
Positive Requirements
- The app shall allow to delete a daily and remove it from the daily list.
- The app shall persist deleted dailies after page reload.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#delete-daily-todo)

#### **Complete Daily Todo:** 
Positive Requirements
- The app shall allow to mark a daily as complete.
- The app shall add a line-through to daily text when marked as completed.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#complete-daily-todo)

#### **Reorder Daily Todos:** 
Positive Requirements
- The app shall allow to reorder dailies by dragging them up and down.
- The app shall persist reordered dailies after a page reload.
- The app shall allow to edit reordered dailies.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#reorder-daily-todos)

#### **Next Day Activation:** 
Positive Requirements
- The app shall reactivate completed dailies at the start of the next day.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#next-day-activation)

#### **Streak Counter:** 
Positive Requirements
- The app shall update streak counter correctly when a daily is completed consecutively.
- The app shall reset the streak counter to 0 when a daily is not completed for more than 1 day.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#streak-counter)

### Learnings Section

**Learning Input and Display**
* Users can input learnings related to productivity.
* Learnings are displayed in a table format with the learning text and the number of occurrences.
* Learnings are ordered based on the number of occurrences, with the most repeated learnings displayed first.

**Learning Chart**
* Display a bar chart showing learnings from highest to lowest occurrences.
* Allow users to quickly assess the frequency of repeated learnings.

### Blog Section

**Blog Posting**
* Users can write and upload blog posts related to productivity.
* Blog posts can include text, images, and links.
* Posts can be saved as drafts or published publicly.

## **API Requirements:**

### **Authentication Section:**

#### **Login User:**
Positive Requirements
- The app shall allow a user to log in with valid (existing) data.
- The app shall include a success message in its response.
- The app shall include the correct user properties in its response.

Negative Requirements
- The app shall not allow a user to log in with invalid (unexisting) data.
- The app shall not allow a user to log in with empty data.
- The app shall respond with a message indicating any missing credentials.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#login-user-api)

#### **Register User:**
Positive Requirements
- The app shall allow a user to register with valid data.
- The app shall respond with a success message when registering user.
- The app shall respond with the correct properties for the registered user.

Negative Requirements
- The app shall not allow a user to register with invalid (existing) data.
- The app shall not allow a user to register with empty data.
- The app shall respond with a message indicating any missing credentials.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#register-user-api)

### **Todo Section:**

#### **Create Todo:** 
Positive Requirements
- The app shall allow a user to create a todo with valid data.
- The app shall have correct success message on response.
- The app shall have properties of correct type.  
- The app shall have last id on response.
- The app shall add +1 to the current number of todos.

Negative Requirements
- The app shall not allow a user to create a todo with invalid data.
- The app shall not allow a user to create todo with empty data.
- The app shall respond with a message indicating any missing data.
- The app shall not create a todo with invalid token.

[(See test cases)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/api/create-todo.cy.js)

#### **Read Todo:** 
Positive Requirements
- The app shall allow a user to retrieve all existing todos.
- The app shall allow a user to retrieve a specific todo.
- The app shall have completed and description properties on returned todos.
- The app shall have the correct type on returned todos.

Negative Requirements
- The app shall not allow a user to retrieve a todo with invalid token.

[(See test cases)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/api/read-todo.cy.js)

#### **Update Todo:** 
Positive Requirements
- The app shall allow a user to update a specific todo with valid data.

Negative Requirements
- The app shall not allow a user to update a todo with invalid data.
- The app shall not allow a user to update a todo with invalid id.
- The app shall not allow a user to update todo with empty data.
- The app shall respond with a message indicating any missing data.
- The app shall not allow a user to update a todo with invalid token.

[(See test cases)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/api/update-todo.cy.js)

#### **Delete Todo:** 
Positive Requirements
- The app shall allow a user to delete a specific todo with valid id.
- The app shall subtract -1 to the current number of todos when deleting one.

Negative Requirements
- The app shall not allow a user to delete a todo with invalid id.
- The app shall not allow a user to delete a todo with invalid token.

[(See test cases)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/api/delete-todo.cy.js)

## Non-Functional Requirements

### Components

**Todo Section**
- The app shall display h1 heading with the text "To Dos".
- The app shall display first statistics block with the text "Completed todos:".
- The app shall display second statistics block with the text "Avg daily completed todos:".
- The app shall display third statistics block with the text "Percentage difference:".
- The app shall display input with placeholder text "Add new todos...".
- The app shall display button with the text "Add Todo".

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#component-testing)

### Performance
* The application should load within 3 seconds on standard internet connections.
* The app should be responsive, providing a seamless experience on various devices and screen sizes.

### Security
* User data, including todos and learnings, should be securely stored and encrypted.
* Users should be required to log in with secure authentication methods.

### Scalability
* The application should handle a minimum of 10,000 concurrent users without significant performance degradation.

### Usability
* The user interface should be intuitive and user-friendly.
* Provide clear instructions and tooltips for features.

## Assumptions and Constraints
* Assumption: Users have a basic understanding of web applications.
* Constraint: The application will be developed using specific technologies and frameworks (to be determined based on the development environment).

## Conclusion
This Requirements Document provides a detailed overview of the functionalities and features expected in the Productivity App. Developers and stakeholders should use this document as a guide throughout the development process to ensure the successful implementation of the application.