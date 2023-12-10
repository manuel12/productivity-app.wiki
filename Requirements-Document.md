# Productivity App Requirements Document

## Introduction
The Productivity App is a web-based application designed to enhance users' productivity by providing a comprehensive platform for managing tasks, setting daily goals, recording learnings, and sharing insights through a blog section. This document outlines the functional and non-functional requirements of the application based on the provided overview.

## Functional Requirements

### Todo Section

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

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#1-add-todo--tests-code)

#### **Edit Todo:** 
Positive Requirements
- The app shall allow to edit a todo.
- The app shall persist edited todos after page reload.

Negative Requirements
- The app shall now allow to edit a todo so it has more than 40 characters.
- The app shall display an error label "Todo cannot contain more than 40 characters" when edited todo exceeds that amount.
- The app shall not allow to edit a todo so it has less than 3 characters.
- The app shall display an error label "Todo cannot contain less than 3 characters" when edited todo falls below that amount.


[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#2-edit-todo-tests-code)

#### **Delete Todo:**
Positive Requirements
- The app shall allow to delete a todo and remove it from the list.
Negative Requirements
- The app shall not show deleted todos after page reload.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#3-delete-todo-tests-code)

#### 4. **Mark Todo as Complete:** 
Positive Requirements
- The app shall allow to mark a todo as complete.
- The app shall allow to move the completed todo to the completed todos list.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#4-mark-todo-as-complete-tests-code)

#### **Reorder Todos:** 
Positive Requirements
- The app shall allow to reorder todos by dragging them up and down.
- The app shall persist reordered todos order after page reload.
- The app shall allow to edit reordered todos.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#5-reorder-todos-tests-code) 

#### **Todo Statistics Display:** 
Positive Requirements
- The app shall display the number of completed todos for the day.
- The app shall display the average number of completed todos per day.
- The app shall display the percentage increase/decrease indicator for completed todos.

Negative Requirements
- The app shall display 0 as the number of completed todos today when user sets todos as complete and then sets them as uncomplete.
- The app shall display 0 as the number of average daily completed todos today when user sets todos as complete and then sets them as uncomplete.
- The app shall display 0% as the number of percentage difference when user sets todos as complete and then sets them as uncomplete.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#6-todo-statistics-display) 

#### **Percentage Steps Calculation:** 
Positive Requirements
- The app shall display the correct calculation of percentage steps for comparison: 5%, 10%, 15%, 20%, 25%, 50%, 75%, 90%, 100%.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#7-percentage-steps-calculation) 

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

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#8-tabs) 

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

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#1-add-daily-todo-test-code)

#### **Edit Daily Todo:** 
Positive Requirements
- The app shall allow to edit an existing daily.
- The app shall persist edited dailies after page reload.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#2-edit-daily-todo-test-code)

#### **Delete Daily Todo:** 
Positive Requirements
- The app shall allow to delete a daily and remove it from the daily list.
- The app shall persist deleted dailies after page reload.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#3-delete-daily-todo-test-code)

#### **Complete Daily Todo:** 
Positive Requirements
- The app shall allow to mark a daily as complete.
- The app shall add a line-through to daily text when marked as completed.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#4-complete-daily-todo-test-code)

#### **Reorder Daily Todos:** 
Positive Requirements
- The app shall allow to reorder dailies by dragging them up and down.
- The app shall persist reordered dailies after a page reload.
- The app shall allow to edit reordered dailies.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#5-reorder-daily-todos)

#### **Next Day Activation:** 
Positive Requirements
- The app shall reactivate completed dailies at the start of the next day.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#6-next-day-activation)

#### **Streak Counter:** 
Positive Requirements
- The app shall update streak counter correctly when a daily is completed consecutively.
- The app shall reset the streak counter to 0 when a daily is not completed for more than 1 day.

[(See test cases)](https://github.com/manuel12/productivity-app/wiki/Test-Case-List#7-streak-counter)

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

## Non-Functional Requirements

### Components

**Todo Section**
- The app shall display h1 heading with the text "To Dos".
- The app shall display first statistics block with the text "Completed todos:".
- The app shall display second statistics block with the text "Avg daily completed todos:".
- The app shall display third statistics block with the text "Percentage difference:".
- The app shall display input with placeholder text "Add new todos...".
- The app shall display button with the text "Add Todo".

[(See test cases)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/component/todo/TodoPage.cy.js)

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