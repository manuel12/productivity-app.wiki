# Productivity App Requirements Document

## 1. Introduction
The Productivity App is a web-based application designed to enhance users' productivity by providing a comprehensive platform for managing tasks, setting daily goals, recording learnings, and sharing insights through a blog section. This document outlines the functional and non-functional requirements of the application based on the provided overview.

## 2. Functional Requirements

### 2.1 Todo Section

#### 1. **Add Todo:** 
- The app shall allow to add a todo by writing on input and clicking on a "Add todo" button.
- The app shall allow to add a todo by writing on input and pressing enter key.
- The app shall display addded todos correctly on the list.
- The app shall persist todos after page reload.
- The app shall not allow to add a todo with more than 40 characters.
- The app shall not allow to add a todo when leaving input field empty.

_Test Cases:_  [(Add)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#1-add-todo--tests-code)

#### 2. **Edit Todo:** 
- The app shall allow to edit a todo.
- The app shall persist edited todos after page reload.

_Test Cases:_  [(Edit)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#2-edit-todo-tests-code)

#### 3. **Delete Todo:**
- The app shall allow to delete a todo and remove it from the list.
- The app shall not show deleted todos after page reload.

_Test Cases:_  [(Delete)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#3-delete-todo-tests-code)

#### 4. **Mark Todo as Complete:** 
- The app shall allow to mark a todo as complete.
- The app shall allow to move the completed todo to the completed todos list.

_Test Cases:_  [(Complete)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#4-mark-todo-as-complete-tests-code)

#### 5. **Reorder Todos:** 
- The app shall allow to reorder todos by dragging them up and down.
- The app shall persist reordered todos order after page reload.
- The app shall allow to edit reordered todos.

_Test Cases:_   [(Reorder)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#5-reorder-todos-tests-code) 

#### 6. **Todo Statistics Display:** 
- The app shall display the number of completed todos for the day.
- The app shall display the average number of completed todos per day.
- The app shall display the percentage increase/decrease indicator for completed todos.

_Test Cases:_   [(Statistics)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#6-todo-statistics-display) 

#### 7. **Percentage Steps Calculation:** 
- The app shall display the correct calculation of percentage steps for comparison: 5%, 10%, 15%, 20%, 25%, 50%, 75%, 90%, 100%.

_Test Cases:_   [(Percentage Steps)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#7-percentage-steps-calculation) 

**2.1.2 Todo Statistics** 
* Display the number of completed todos for the day.
* Display the average number of completed todos per day.
* Show a percentage increase/decrease indicator comparing daily completed todos to the average.

_Test Cases:_ [(Statistics Display)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#6-todo-statistics-display-tests-code) 

**2.1.3 Percentage Steps Calculation**  [(Percentage Steps)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#7-percentage-steps-calculation-tests-code) 
* Calculate percentage steps for comparison: 5%, 10%, 15%, 20%, 25%, 50%, 75%, 90%, 100%.

_Test Cases:_ [(Percentage Steps)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#7-percentage-steps-calculation-tests-code) 

### 2.2 Dailies Section

**2.2.1 Daily Todos Management** 
#### 1. **Add Daily Todo:** 
- The app shall allow to add a daily by writing on input and clicking the "Add daily" button.
- The app shall allow to add a daily by writing on input and pressing enter key.
- The app shall display the daily correctly on the list.
- The app shall persist added dailies after page reload.
- The app shall not add dailies with more than 40 characters.
- The app shall not add dailies when leaving the input empty.

[(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/daily/add-daily-todo.cy.js)

#### 2. **Edit Daily Todo:** 
- The app shall allow to edit an existing daily.
- The app shall persist edited dailies after page reload.

[(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/daily/edit-daily-todo.cy.js)

#### 3. **Delete Daily Todo:** 
- The app shall allow to delete a daily and remove it from the daily list.
- The app shall persist deleted dailies after page reload.

#### 4. **Complete Daily Todo:** 
- The app shall allow to mark a daily as complete.
- The app shall add a line-through to daily text when marked as completed.

[(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/daily/complete-daily-todo.cy.js)

#### 5. **Reorder Daily Todos:** 
- The app shall allow to reorder dailies by dragging them up and down.
- The app shall persist reordered dailies after a page reload.
- The app shall allow to edit reordered dailies.

#### 6. **Next Day Activation:** 
- The app shall reactivate completed dailies at the start of the next day.

[(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/daily/next-day-activation.cy.js)

#### 7. **Streak Counter:** 
- The app shall update streak counter correctly when a daily is completed consecutively.
- The app shall reset the streak counter to 0 when a daily is not completed for more than 1 day.

_Test Cases:_ [(Add)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#1-add-daily-todo-test-code) | [(Edit)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#2-edit-daily-todo-test-code) | [(Delete)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#3-delete-daily-todo-test-code) |  [(Complete)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#4-complete-daily-todo-test-code) |  [(Reorder)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#5-reorder-daily-todos)

### 2.3 Learnings Section

**2.3.1 Learning Input and Display**
* Users can input learnings related to productivity.
* Learnings are displayed in a table format with the learning text and the number of occurrences.
* Learnings are ordered based on the number of occurrences, with the most repeated learnings displayed first.

**2.3.2 Learning Chart**
* Display a bar chart showing learnings from highest to lowest occurrences.
* Allow users to quickly assess the frequency of repeated learnings.

### 2.4 Blog Section

**2.4.1 Blog Posting**
* Users can write and upload blog posts related to productivity.
* Blog posts can include text, images, and links.
* Posts can be saved as drafts or published publicly.

## 3. Non-Functional Requirements

### Components

**Todo Section**
* A h1 heading with text "To Dos".
* The 3 statistics blocks have text "Completed todos:", "Avg daily completed todos:" and "Percentage difference:" respectively.
* The input should have placeholder text "Add new todos...".
* The button should  have text "Add Todo".

### 3.1 Performance
* The application should load within 3 seconds on standard internet connections.
* The app should be responsive, providing a seamless experience on various devices and screen sizes.

### 3.2 Security
* User data, including todos and learnings, should be securely stored and encrypted.
* Users should be required to log in with secure authentication methods.

### 3.3 Scalability
* The application should handle a minimum of 10,000 concurrent users without significant performance degradation.

### 3.4 Usability
* The user interface should be intuitive and user-friendly.
* Provide clear instructions and tooltips for features.

## 4. Assumptions and Constraints
* Assumption: Users have a basic understanding of web applications.
* Constraint: The application will be developed using specific technologies and frameworks (to be determined based on the development environment).

## 5. Conclusion
This Requirements Document provides a detailed overview of the functionalities and features expected in the Productivity App. Developers and stakeholders should use this document as a guide throughout the development process to ensure the successful implementation of the application.