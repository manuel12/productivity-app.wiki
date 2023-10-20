### Test Case List

#### **Functional Testing:**

**Todo Section:**
1. **Add Task:**
   - Verify a new task can be added to the Todo section.
   - Validate the task appears in the task list.

2. **Edit Task:**
   - Verify an existing task can be edited.
   - Validate the task text updates correctly.

3. **Delete Task:**
   - Verify a task can be deleted from the Todo section.
   - Validate the task is removed from the task list.

4. **Mark Task as Complete:**
   - Verify a task can be marked as complete.
   - Validate the task moves to the completed tasks list.

5. **Reorder Tasks:**
   - Verify tasks can be reordered by dragging them up and down.
   - Validate the tasks' order updates correctly.

6. **Task Statistics Display:**
   - Verify the number of completed tasks for the day is displayed.
   - Verify the average number of completed tasks per day is displayed.
   - Verify the percentage increase/decrease indicator comparing daily completed tasks to the average is displayed.
   
7. **Percentage Steps Calculation:**
   - Verify the correct calculation of percentage steps for comparison: 5%, 10%, 15%, 20%, 25%, 50%, 75%, 90%, 100%.

**Dailies Section:**
1. **Add Daily Task:**
   - Verify a new daily task can be added.
   - Validate the task appears in the daily tasks list.

2. **Complete Daily Task:**
   - Verify a daily task can be marked as complete.
   - Validate the task is grayed out and marked as completed.

3. **Next Day Activation:**
   - Verify completed daily tasks are reactivated at the start of the next day.
   - Validate completed tasks become active again.

4. **Streak Counter:**
   - Verify the streak counter updates correctly when a daily task is completed consecutively.
   - Validate the streak counter resets when a daily task is missed.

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

#### **Performance Testing:**

1. **Loading Time:**
   - Measure and validate the app's loading time on standard internet connections (should load within 3 seconds).

2. **Responsiveness:**
   - Test the app's responsiveness on desktop, tablet, and mobile devices.
   - Validate the user interface elements adjust correctly to different screen sizes.

#### **Security Testing:**

1. **Data Encryption:**
   - Verify user data, including tasks and learnings, is securely stored and encrypted.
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