# Test Case List
✅ = Automated Test Case implemented
## **Functional Testing:**

### **Todo Section:**

#### 1. **Add Todo:** 
   - ✅ should add a todo by writing on input and clicking on a "Add todo" button.
   - ✅ should add a todo by writing on input and pressing enter key.
   - ✅ should display added todos correctly on the list.
   - ✅ should persist todos after page reload.
   - ✅ should not allow to add a todo with more than 40 characters.
   - ✅ should not allow to add a todo when leaving input field empty.

[(tests code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/add-todo.cy.js)

#### 2. **Edit Todo:** 
   - ✅ should edit a todo.
   - ✅ should persist edited todos after page reload.

[(tests code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/edit-todo.cy.js)

#### 3. **Delete Todo:**
   - ✅ should delete a todo and remove it from the list.
   - ✅ should not show deleted todos after page reload.

[(tests code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/delete-todo.cy.js)

#### 4. **Mark Todo as Complete:** 
   - ✅ should mark a todo as complete.
   - should move the completed todo to the completed todos list.

[(tests code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/complete-todo.cy.js)

#### 5. **Reorder Todos:** 
   - ✅ should reorder todos by dragging them up and down.
   - ✅ should persist reordered todos order after page reload.
   - ✅ should edit reordered todos.

[(tests code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/reorder-todo.cy.js)

#### 6. **Todo Statistics Display:** 
   - ✅ should display the number of completed todos for the day.
   - should display the average number of completed todos per day.
   - ✅ should display the percentage increase/decrease indicator for completed todos.


[(tests code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/statistics-display.cy.js)
   
#### 7. **Percentage Steps Calculation:** 
   - should display the correct calculation of percentage steps for comparison: 5%, 10%, 15%, 20%, 25%, 50%, 75%, 90%, 100%.

[(tests code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/statistics-display.cy.js)

#### 8. **Tabs:** 
   - ✅ should display 3 tabs above the todos list: "All", "Completed", "Uncompleted".
   - ✅ should by default have All tab active.
   - ✅ should by default display all existing todos.
   - ✅ should display all todos when user clicks on the "All" tab.
   - ✅ should display only completed todos when user clicks on the "Completed" tab.
   - ✅ should display only uncomplete todos when user clicks on the "Uncompleted" tab.

[(tests code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/todo/tabs.cy.js)

### **Dailies Section:**
#### 1. **Add Daily Todo:** 
   - ✅ should add a daily by writing on input and clicking the "Add daily" button.
   - ✅ should add a daily by writing on input and pressing enter key.
   - ✅ should display the daily correctly on the list.
   - should persist added dailies after page reload.
   - ✅ should not add dailies with more than 40 characters.
   - ✅ should not add dailies when leaving the input empty.

[(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/daily/add-daily-todo.cy.js)

#### 2. **Edit Daily Todo:** 
   - ✅ should edit an existing daily.
   - should persist edited dailies after page reload.

[(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/daily/edit-daily-todo.cy.js)

#### 3. **Delete Daily Todo:** 
   - ✅ should delete a daily and remove it from the daily list.
   - should persist deleted dailies after page reload.

[(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/daily/delete-daily-todo.cy.js)

#### 4. **Complete Daily Todo:** 
   - ✅ should mark a daily as complete.
   - ✅ should add a line-through to daily text when marked as completed.

[(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/daily/complete-daily-todo.cy.js)

#### 5. **Reorder Daily Todos:** 
   - should reorder dailies by dragging them up and down.
   - should persist reordered dailies after a page reload.
   - should edit reordered dailies.

#### 6. **Next Day Activation:** 
   - ✅ should reactivate completed dailies at the start of the next day.

[(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/daily/next-day-activation.cy.js)

#### 7. **Streak Counter:** 
   - ✅ should update streak counter correctly when a daily is completed consecutively.
   - ✅ should reset the streak counter to 0 when a daily is not completed for more than 1 day.

[(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/daily/streak-counter.cy.js)

### **Learnings Section:**
#### 1. **Add Learning:**
   - Verify a new learning can be added.
   - Verify the learning appears in the learnings table.

#### 2. **Ordering of Learnings:**
   - Verify learnings are ordered based on the number of occurrences.
   - Verify most repeated learnings appear first.

### **Blog Section:**
#### 1. **Write a Blog Post:**
   - Verify a user can create and save a new blog post.
   - Verify the post appears in the drafts section.

#### 2. **Publish a Blog Post:**
   - Verify a draft blog post can be published.
   - Verify the post is visible publicly.

## **API Testing:**
### **Todo Section:**

#### 1. **Create Todo:** [(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/api/create-todo.cy.js)
   - ✅ should create a todo with valid data.
   - ✅ should have correct success message on response.
   - ✅ should have properties of correct type.  
   - ✅ should have last id on response.
   - ✅ should add +1 to the current number of todos.
   - ✅ should not create a todo with invalid data.

#### 2. **Read Todo:** [(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/api/read-todo.cy.js)
   -  should retrieve all existing todos.
   -  should retrieve a specific todo.
   -  should have completed and description properties on returned todos.
   -  should have the correct type on returned todos.

#### 3. **Update Todo:** [(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/api/update-todo.cy.js)
   - ✅ should update a specific todo with valid data.
   - ✅ should not update a todo with invalid data.
   - ✅ should not update a todo with invalid id.

#### 4. **Delete Todo:** [(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/api/delete-todo.cy.js)
   - ✅ should delete a specific todo with valid id.
   - ✅ should subtract -1 to the current number of todos when deleting one.
   - ✅ should not delete a todo with invalid id.

## **Component Testing:**

**Todo Section:** [(test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/component/todo/TodoPage.cy.js)
- ✅ should display h1 heading with the text "To Dos".
- ✅ should display first statistics block with the text "Completed todos:".
- ✅ should display second statistics block with the text "Avg daily completed todos:".
- ✅ should display third statistics block with the text "Percentage difference:".
- ✅ should display input with placeholder text "Add new todos...".
- ✅ should display button with the text "Add Todo".

## **Performance Testing:**

1. **Loading Time:**
   - Measure and validate the app's loading time on standard internet connections (should load within 3 seconds).

2. **Responsiveness:**
   - Test the app's responsiveness on desktop, tablet, and mobile devices.
   - Verify the user interface elements adjust correctly to different screen sizes.

#### **Security Testing:**

1. **Data Encryption:**
   - Verify user data, including todos and learnings, is securely stored and encrypted.
   - Verify data cannot be accessed without proper authentication.

## **Scalability Testing:**

1. **Concurrency Test:**
   - Simulate a load of 10,000 concurrent users.
   - Verify the app's performance and responsiveness under high load.

## **Usability Testing:**

1. **User Interface Intuitiveness:**
   - Evaluate the intuitiveness of the user interface.
   - Verify that users can easily navigate through different sections of the app.

2. **Clear Instructions and Tooltips:**
   - Verify the presence of clear instructions and tooltips for features.
   - Verify that users can understand the functionality of different elements.

## **Compatibility Testing:**

1. **Browser Compatibility:**
   - Test the app on Chrome, Firefox, and Safari browsers.
   - Verify that all features work as expected without any layout or functionality issues.

2. **Device Compatibility:**
   - Test the app on desktop, tablet, and mobile devices.
   - Verify that the app is usable and responsive on different devices.

--- 

These test cases cover all aspects outlined in the Productivity App Requirements Document. Each test case can be further detailed with specific test steps, expected outcomes, and actual results during the testing process.