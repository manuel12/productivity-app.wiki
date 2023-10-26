### Test Case Table


| Test Case ID | Test Case Description                                                  | Cypress Test Case Name                                        | Implemented |
|--------------|------------------------------------------------------------------------|--------------------------------------------------------------|-------------|
| 0 | Verify a heading with text "To Dos" is displayed on the todos section. | should display a heading with text "To Dos" in the todo section | No
| 1            | Verify a new todo can be added to the Todo section.                    | should add todo when clicking Add todo button               | ✅          |
| 2            | Verify user can add todo by clicking on "Add todo" button.             | should add todo by clicking on "Add todo" button            | ✅          |
| 3            | Verify user can add todo by pressing enter.                             | should add todo by pressing enter                           | ✅          |
| 4            | Validate the todo appears in the todo list.                            | should validate the todo appears in the todo list          | No          |
| 5            | Verify todos cannot be added with more than 40 characters.              | should not add todo with more than 40 characters           | ✅          |
| 6            | Verify an existing todo can be edited.                                  | should edit an existing todo and update it correctly        | ✅          |
| 7            | Validate the todo text updates correctly.                               | should validate the todo text updates correctly             | ✅          |
| 8            | Verify a todo can be deleted from the Todo section.                    | should delete a todo and remove it from the todo list      | ✅         |
| 9            | Validate the todo is removed from the todo list.                        | should validate the todo is removed from the todo list      | ✅         |
| 10           | Verify a todo can be marked as complete.                                 | should mark a todo as complete and move it to completed todos list | ✅          |
| 11           | Validate the todo moves to the completed todos list.                    | should validate the todo moves to the completed todos list  | No         |
| 12           | Verify todos can be reordered by dragging them up and down.             | should reorder todos by dragging them up and down          | ✅          |
| 13           | Validate the todos' order updates correctly.                            | should validate the todos' order updates correctly          | ✅          |
| 14           | Verify the number of completed todos for the day is displayed.          | should display the number of completed todos for the day    | ✅          |
| 15           | Verify the average number of completed todos per day is displayed.      | should display the average number of completed todos per day | ✅          |
| 16           | Verify the percentage increase/decrease indicator comparing daily completed todos to the average is displayed. | should display the percentage increase/decrease indicator comparing daily completed todos to the average | ✅          |
| 17           | Verify the correct calculation of percentage steps for comparison: 5%, 10%, 15%, 20%, 25%, 50%, 75%, 90%, 100%. | should calculate percentage steps for comparison: 5%, 10%, 15%, 20%, 25%, 50%, 75%, 90%, 100% | No          |


### Test Case List
✅ = Automated Test Case implemented
#### **Functional Testing:**

**Todo Section:** [Functional Requirements](https://github.com/manuel12/productivity-app/wiki/Requirements-Document#21-todo-section)
- Verify a heading with text "To Dos" is displayed on the todos section.

1. **Add Todo:**  [Automated Test Cases](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/add-todo.cy.js)
   - ✅ Verify user can add todo by clicking on a "Add todo" button.
   - ✅ Verify user can add todo by pressing enter.
   - Validate the todo appears in the todo list.
   - ✅ Verify todos cannot be added with more than 40 characters.

2. **Edit Todo:** [Automated Test Cases](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/edit-todo.cy.js)
   - ✅ Verify an existing todo can be edited and updates correctly.

3. **Delete Todo:** [Automated Test Cases](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/delete-todo.cy.js)
   - ✅ Verify a todo can be deleted and removed from the todo list.

4. **Mark Todo as Complete:** [Automated Test Cases](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/complete-todo.cy.js)
   - ✅ Verify a todo can be marked as complete.
   - Verify the todo moves to the completed todo list.

5. **Reorder Todos:** [Automated Test Cases](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/reorder-todo.cy.js)
   - ✅ Verify todos can be reordered by dragging them up and down and the order updates correctly.

6. **Todo Statistics Display:** [Automated Test Cases](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/statistics-display.cy.js)
   - ✅ Verify the number of completed todos for the day is displayed.
   - Verify the average number of completed todos per day is displayed.
   - ✅ Verify the percentage increase/decrease indicator for completed todos is displayed.
   
7. **Percentage Steps Calculation:** [Automated Test Cases](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/statistics-display.cy.js)
   - Verify the correct calculation of percentage steps for comparison: 5%, 10%, 15%, 20%, 25%, 50%, 75%, 90%, 100%.

**Dailies Section:**
1. **Add Daily Todo:**
   - Verify a new daily todo can be added.
   - Validate the todo appears in the daily todos list.

2. **Complete Daily Todo:**
   - Verify a daily todo can be marked as complete.
   - Validate the todo is grayed out and marked as completed.

3. **Next Day Activation:**
   - Verify completed daily todos are reactivated at the start of the next day.
   - Validate completed todos become active again.

4. **Streak Counter:**
   - Verify the streak counter updates correctly when a daily todo is completed consecutively.
   - Validate the streak counter resets when a daily todo is missed.

**Learnings Section:**
1. **Add Learning:**
   - Verify a new learning can be added.
   - Validate the learning appears in the learnings table.

2. **Ordering of Learnings:**
   - Verify learnings are ordered based on the number of occurrences.
   - Validate most repeated learnings appear first.

**Blog Section:**
1. **Write a Blog Post:**
   - Verify a user can create and save a new blog post.
   - Validate the post appears in the drafts section.

2. **Publish a Blog Post:**
   - Verify a draft blog post can be published.
   - Validate the post is visible publicly.

#### **API Testing:**
**Todo Section:**
1. **Create Todo:**
   - Verify a todo is created when requesting with valid data.
   - Verify created todo properties have correct type.
   - Verify creating a todo add +1 to the current number of todos.
   - Verify created todo returns last id.

   (NEW)
   - Verify a todo is not created with invalid data.

2. **Read Todo:**
   - Verify all existing todos can be retrieved.
   - Verify a specific todo can be retrieved.
   - Verify returned todos have completed and description properties.
   - Verify returned todos have the correct type.

3. **Update Todo:**
   - Verify a specific todo can be updated.
   
   (NEW)
   - Verify a todo is not updated with invalid data.

4. **Delete Todo:**
   - Verify a  specific todo can be deleted.
   - Verify the id returned is the id from the deleted todo.
   
   (NEW)
   - Verify a todo is not deleted with invalid data.

#### **Performance Testing:**

1. **Loading Time:**
   - Measure and validate the app's loading time on standard internet connections (should load within 3 seconds).

2. **Responsiveness:**
   - Test the app's responsiveness on desktop, tablet, and mobile devices.
   - Validate the user interface elements adjust correctly to different screen sizes.

#### **Security Testing:**

1. **Data Encryption:**
   - Verify user data, including todos and learnings, is securely stored and encrypted.
   - Validate data cannot be accessed without proper authentication.

#### **Scalability Testing:**

1. **Concurrency Test:**
   - Simulate a load of 10,000 concurrent users.
   - Verify the app's performance and responsiveness under high load.

#### **Usability Testing:**

1. **User Interface Intuitiveness:**
   - Evaluate the intuitiveness of the user interface.
   - Validate that users can easily navigate through different sections of the app.

2. **Clear Instructions and Tooltips:**
   - Verify the presence of clear instructions and tooltips for features.
   - Validate that users can understand the functionality of different elements.

#### **Compatibility Testing:**

1. **Browser Compatibility:**
   - Test the app on Chrome, Firefox, and Safari browsers.
   - Validate that all features work as expected without any layout or functionality issues.

2. **Device Compatibility:**
   - Test the app on desktop, tablet, and mobile devices.
   - Validate that the app is usable and responsive on different devices.

--- 

These test cases cover all aspects outlined in the Productivity App Requirements Document. Each test case can be further detailed with specific test steps, expected outcomes, and actual results during the testing process.