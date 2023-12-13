# Test Case List
✅ = Automated Test Case implemented
## **Functional Testing:**

### **Todo Section:**

#### **Add Todo:** 
Positive tests
- ✅ should add a todo by writing on input and clicking on a "Add todo" button.
- ✅ should add a todo by writing on input and pressing enter key.
- ✅ should display added todos correctly on the list.
- ✅ should persist todos after page reload.

Negative tests
- ✅ should not allow to add a todo with more than 40 characters.
- ✅ should display an error label "Todos cannot be more than 40 characters" when exceeding that amount.
- ✅ should not allow to add a todo when leaving input field empty.
- ✅ should display an error label indicating "Todos cannot be less than 3 characters" when falling below that amount.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/functional/todo/add-todo.cy.js)

#### **Edit Todo:** 
Positive tests
- ✅ should edit a todo.
- ✅ should persist edited todos after page reload.

Negative Requirements
- ✅ should not allow to edit a todo so it has more than 40 characters.
- ✅ should display an error label "Todo cannot contain more than 40 characters" when edited todo exceeds that amount.
- ✅ should not allow to edit a todo so it has less than 3 characters.
- ✅ should display an error label "Todo cannot contain less than 3 characters" when edited todo falls below that amount.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/functional/todo/edit-todo.cy.js)

#### **Delete Todo:**
Positive tests
- ✅ should delete a todo and remove it from the list.
- ✅ should not show deleted todos after page reload.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/functional/todo/delete-todo.cy.js)

#### **Mark Todo as Complete:** 
Positive tests
- ✅ should mark a todo as complete.
- ✅ should move the completed todo to the completed todos list.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/functional/todo/complete-todo.cy.js)

#### **Reorder Todos:** 
Positive tests
- ✅ should reorder todos by dragging them up and down.
- ✅ should persist reordered todos order after page reload.
- ✅ should edit reordered todos.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/functional/todo/reorder-todo.cy.js)

#### **Todo Statistics Display:** 
Positive tests
- ✅ should display the number of completed todos for the day.
- ✅ should display the average number of completed todos per day.
- ✅ should display the percentage increase/decrease indicator for completed todos.

Negative Requirements
- ✅ should display 0 as the number of completed todos today when user sets todos as complete and then sets them as uncomplete.
- ✅ should display 0 as the number of average daily completed todos today when user sets todos as complete and then sets them as uncomplete.
- ✅ should display 0% as the number of percentage difference when user sets todos as complete and then sets them as uncomplete.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/functional/todo/statistics-display.cy.js)
   
#### **Percentage Steps Calculation:** 
Positive tests
- should display the correct calculation of percentage steps for comparison: 5%, 10%, 15%, 20%, 25%, 50%, 75%, 90%, 100%.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/functional/todo/statistics-display.cy.js)

#### **Tabs:** 
Positive tests
- ✅ should display 3 tabs above the todos list: "All", "Completed", "Uncompleted".
- ✅ should by default have All tab active.
- ✅ should by default display all existing todos.
- ✅ should display all todos when user clicks on the "All" tab.
- ✅ should display only completed todos when user clicks on the "Completed" tab.
- ✅ should display only uncomplete todos when user clicks on the "Uncompleted" tab.
- ✅ should only have 1 active tab at any moment.
- ✅ should have as active tab the last tab clicked.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/functional/todo/tabs.cy.js)

### **Dailies Section:**
#### **Add Daily Todo:** 
Positive tests
- ✅ should add a daily by writing on input and clicking the "Add daily" button.
- ✅ should add a daily by writing on input and pressing enter key.
- ✅ should display the daily correctly on the list.
- should persist added dailies after page reload.

Negative tests
- ✅ should not add dailies with more than 40 characters.
- ✅ should not add dailies when leaving the input empty.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/functional/daily/add-daily-todo.cy.js)

#### **Edit Daily Todo:** 
Positive tests
- ✅ should edit an existing daily.
- should persist edited dailies after page reload.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/functional/daily/edit-daily-todo.cy.js)

#### **Delete Daily Todo:** 
Positive tests
- ✅ should delete a daily and remove it from the daily list.
- should persist deleted dailies after page reload.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/functional/daily/delete-daily-todo.cy.js)

#### **Complete Daily Todo:** 
Positive tests
- ✅ should mark a daily as complete.
- ✅ should add a line-through to daily text when marked as completed.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/functional/daily/complete-daily-todo.cy.js)

#### **Reorder Daily Todos:** 
Positive tests
- should reorder dailies by dragging them up and down.
- should persist reordered dailies after a page reload.
- should edit reordered dailies.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/functional/daily/reorder-daily.cy.js)

#### **Next Day Activation:** 
Positive tests
- ✅ should reactivate completed dailies at the start of the next day.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/functional/daily/next-day-activation.cy.js)

#### **Streak Counter:** 
Positive tests
- ✅ should update streak counter correctly when a daily is completed consecutively.
- ✅ should reset the streak counter to 0 when a daily is not completed for more than 1 day.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/functional/daily/streak-counter.cy.js)

### **Learnings Section:**
#### **Add Learning:**
- Verify a new learning can be added.
- Verify the learning appears in the learnings table.

#### **Ordering of Learnings:**
- Verify learnings are ordered based on the number of occurrences.
- Verify most repeated learnings appear first.

### **Blog Section:**
#### **Write a Blog Post:**
- Verify a user can create and save a new blog post.
- Verify the post appears in the drafts section.

#### **Publish a Blog Post:**
- Verify a draft blog post can be published.
- Verify the post is visible publicly.

## **API Testing:**
### **Todo Section:**

#### **Create Todo:** 
Positive tests
- ✅ should create a todo with valid data.
- ✅ should have correct success message on response.
- ✅ should have properties of correct type.  
- ✅ should have last id on response.
- ✅ should add +1 to the current number of todos.

Negative tests
- ✅ should not create a todo with invalid data.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/api/create-todo.cy.js)

#### **Read Todo:** 
Positive tests
- should retrieve all existing todos.
- should retrieve a specific todo.
- should have completed and description properties on returned todos.
- should have the correct type on returned todos.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/api/read-todo.cy.js)

#### **Update Todo:** 
Positive tests
- ✅ should update a specific todo with valid data.

Negative tests
- ✅ should not update a todo with invalid data.
- ✅ should not update a todo with invalid id.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/api/update-todo.cy.js)

#### **Delete Todo:** 
Positive tests
- ✅ should delete a specific todo with valid id.
- ✅ should subtract -1 to the current number of todos when deleting one.

Negative tests
- ✅ should not delete a todo with invalid id.

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/e2e/api/delete-todo.cy.js)

## **Component Testing:**

**Todo Section:** 
- ✅ should display h1 heading with the text "To Dos".
- ✅ should display first statistics block with the text "Completed todos:".
- ✅ should display second statistics block with the text "Avg daily completed todos:".
- ✅ should display third statistics block with the text "Percentage difference:".
- ✅ should display input with placeholder text "Add new todos...".
- ✅ should display button with the text "Add Todo".

[(See test code)](https://github.com/manuel12/productivity-app/blob/master/front-end/cypress/component/todo/TodoPage.cy.js)

## **Performance Testing:**

**Loading Time:**
- Measure and validate the app's loading time on standard internet connections (should load within 3 seconds).

**Responsiveness:**
- Test the app's responsiveness on desktop, tablet, and mobile devices.
- Verify the user interface elements adjust correctly to different screen sizes.

#### **Security Testing:**

**Data Encryption:**
- Verify user data, including todos and learnings, is securely stored and encrypted.
- Verify data cannot be accessed without proper authentication.

## **Scalability Testing:**

**Concurrency Test:**
- Simulate a load of 10,000 concurrent users.
- Verify the app's performance and responsiveness under high load.

## **Usability Testing:**

**User Interface Intuitiveness:**
- Evaluate the intuitiveness of the user interface.
- Verify that users can easily navigate through different sections of the app.

**Clear Instructions and Tooltips:**
- Verify the presence of clear instructions and tooltips for features.
- Verify that users can understand the functionality of different elements.

## **Compatibility Testing:**

**Browser Compatibility:**
- Test the app on Chrome, Firefox, and Safari browsers.
- Verify that all features work as expected without any layout or functionality issues.

**Device Compatibility:**
- Test the app on desktop, tablet, and mobile devices.
- Verify that the app is usable and responsive on different devices.

--- 

These test cases cover all aspects outlined in the Productivity App Requirements Document. Each test case can be further detailed with specific test steps, expected outcomes, and actual results during the testing process.