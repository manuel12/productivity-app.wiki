# Test Case List
✅ = Automated Test Case implemented
## **Functional Testing:**

### **Todo Section:** [Functional Requirements](https://github.com/manuel12/productivity-app/wiki/Requirements-Document#21-todo-section)

#### 1. **Add Todo:**  [(tests code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/add-todo.cy.js)
   - ✅ Verify a todo can be added by writing on input and clicking on a "Add todo" button.
   - ✅ Verify a todo can be added by writing on input and pressing enter key.
   - ✅ Verify the todo appears correctly on the list.
   - ✅ Verify added todos persist after page reload.
   - ✅ Verify todos cannot be added with more than 40 characters.
   - ✅ Verify todos cannot be added with when leaving the input empty.

#### 2. **Edit Todo:** [(tests code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/edit-todo.cy.js)
   - ✅ Verify an existing todo can be edited and updates correctly.
   - ✅ Verify edited todos persist after page reload.

#### 3. **Delete Todo:** [(tests code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/delete-todo.cy.js)
   - ✅ Verify a todo can be deleted and removed from the todo list.
   - ✅ Verify deleted todos persist after page reload.

#### 4. **Mark Todo as Complete:** [(tests code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/complete-todo.cy.js)
   - ✅ Verify a todo can be marked as complete.
   - Verify the todo moves to the completed todo list.

#### 5. **Reorder Todos:** [(tests code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/reorder-todo.cy.js)
   - ✅ Verify todos can be reordered by dragging them up and down and the order updates correctly.
   - ✅ Verify reordered todos persists after a page reload.
   - ✅ Verify reordered todos can be edited and update correctly.

#### 6. **Todo Statistics Display:** [(tests code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/statistics-display.cy.js)
   - ✅ Verify the number of completed todos for the day is displayed.
   - Verify the average number of completed todos per day is displayed.
   - ✅ Verify the percentage increase/decrease indicator for completed todos is displayed.
   
#### 7. **Percentage Steps Calculation:** [(tests code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/statistics-display.cy.js)
   - Verify the correct calculation of percentage steps for comparison: 5%, 10%, 15%, 20%, 25%, 50%, 75%, 90%, 100%.

### **Dailies Section:**
#### 1. **Add Daily Todo:** [(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/daily/add-daily-todo.cy.js)
   - ✅ Verify a daily can be added by writing on input and clicking the Add Todo button.
   - ✅ Verify a daily can be added by writing on input and pressing enter key.
   - ✅ Verify the daily appears correctly on the list.
   - Verify added dailies persist after page reload.
   - ✅ Verify dailies cannot be added with more than 40 characters.
   - ✅ Verify dailies cannot be added with when leaving the input empty.

#### 2. **Edit Daily Todo:** [(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/daily/edit-daily-todo.cy.js)
   - ✅ Verify an existing daily can be edited and updates correctly.
   - Verify edited dailies persist after page reload.

#### 3. **Delete Daily Todo:** [(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/daily/delete-daily-todo.cy.js)
   - ✅ Verify a daily can be deleted and removed from the todo list.
   - Verify deleted dailies persist after page reload.

#### 4. **Complete Daily Todo:** [(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/daily/complete-daily-todo.cy.js)
   - ✅ Verify a daily can be marked as complete.
   - ✅ Verify a daily text gets a line-though when marked as completed.

#### 5. **Reorder Daily Todos:** 
   - Verify dailies can be reordered by dragging them up and down and the order updates correctly.
   - Verify reordered dailies persists after a page reload.
   - Verify reordered dailies can be edited and update correctly.

#### 6. **Next Day Activation:** [(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/daily/next-day-activation.cy.js)
   - ✅ Verify completed dailies are reactivated at the start of the next day

#### 7. **Streak Counter:** [(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/daily/streak-counter.cy.js)
   - ✅ Verify the streak counter updates correctly when a daily is completed consecutively.
   - ✅ Verify the streak counter resets to 0 when a daily is not completed for more than 1 day.

**Learnings Section:**
1. **Add Learning:**
   - Verify a new learning can be added.
   - Verify the learning appears in the learnings table.

2. **Ordering of Learnings:**
   - Verify learnings are ordered based on the number of occurrences.
   - Verify most repeated learnings appear first.

**Blog Section:**
1. **Write a Blog Post:**
   - Verify a user can create and save a new blog post.
   - Verify the post appears in the drafts section.

2. **Publish a Blog Post:**
   - Verify a draft blog post can be published.
   - Verify the post is visible publicly.

#### **API Testing:**
**Todo Section:**
1. **Create Todo:** [(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/api/create-todo.cy.js)
   - ✅ Verify a todo is created when requesting with valid data.
   - ✅ Verify created todo has correct success message on response.
   - ✅ Verify created todo properties have correct type.  
   - ✅ Verify created todo has last id on response.
   - ✅ Verify creating a todo add +1 to the current number of todos.
   - ✅ Verify a todo is not created with invalid data.

2. **Read Todo:** [(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/api/read-todo.cy.js)
   - ✅ Verify all existing todos can be retrieved.
   - ✅ Verify a specific todo can be retrieved.
   - ✅ Verify returned todos have completed and description properties.
   - ✅ Verify returned todos have the correct type.

3. **Update Todo:** [(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/api/update-todo.cy.js)
   - ✅ Verify a specific todo can be updated when requesting with valid data.
   - ✅ Verify a todo is not updated with invalid data.
   - ✅ Verify a todo is not updated when requesting with invalid id.

4. **Delete Todo:** [(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/api/delete-todo.cy.js)
   - ✅ Verify a specific todo can be deleted when requesting with valid id.
   - ✅ Verify deleting a todo subtracts -1 to the current number of todos.
   - ✅ Verify a todo is not deleted when requesting with invalid id.

#### **Components:**

**Todo Section:** [(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/component/todo/TodoPage.cy.js)
- ✅ Verify an h1 heading with the text "To Dos" is displayed.
- ✅ Verify the first statistics block displays the text "Completed todos:".
- ✅ Verify the second statistics block displays the text "Avg daily completed todos:".
- ✅ Verify the third statistics block displays the text "Percentage difference:".
- ✅ Verify the input has placeholder text "Add new todos...".
- ✅ Verify the button has text "Add Todo".

#### **Performance Testing:**

1. **Loading Time:**
   - Measure and validate the app's loading time on standard internet connections (should load within 3 seconds).

2. **Responsiveness:**
   - Test the app's responsiveness on desktop, tablet, and mobile devices.
   - Verify the user interface elements adjust correctly to different screen sizes.

#### **Security Testing:**

1. **Data Encryption:**
   - Verify user data, including todos and learnings, is securely stored and encrypted.
   - Verify data cannot be accessed without proper authentication.

#### **Scalability Testing:**

1. **Concurrency Test:**
   - Simulate a load of 10,000 concurrent users.
   - Verify the app's performance and responsiveness under high load.

#### **Usability Testing:**

1. **User Interface Intuitiveness:**
   - Evaluate the intuitiveness of the user interface.
   - Verify that users can easily navigate through different sections of the app.

2. **Clear Instructions and Tooltips:**
   - Verify the presence of clear instructions and tooltips for features.
   - Verify that users can understand the functionality of different elements.

#### **Compatibility Testing:**

1. **Browser Compatibility:**
   - Test the app on Chrome, Firefox, and Safari browsers.
   - Verify that all features work as expected without any layout or functionality issues.

2. **Device Compatibility:**
   - Test the app on desktop, tablet, and mobile devices.
   - Verify that the app is usable and responsive on different devices.

--- 

These test cases cover all aspects outlined in the Productivity App Requirements Document. Each test case can be further detailed with specific test steps, expected outcomes, and actual results during the testing process.