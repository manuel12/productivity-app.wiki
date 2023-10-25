# Development

## Our stack is:

### Front-end:
* JavaScript/TypeScript
* React
* FontAwesome
* Chart.js
* ESlint

### Back-end:
* JavaScript/TypeScript
* Express
* Sqlite3

### Tests:
* JavaScript/TypeScript
* Cypress
* Cypress Image Snapshot


# Coding Style and Naming Conventions

_**TODO:**_ add coding style conventions:
* Think on current coding style conventions we've been following and add them here.

## Front-end:

### Components:
* Components that are intended to be used as reusable components should be named as `<Custom[ComponentName]>` so a  reusable Alert component should be named `CustomAlert`.
* We name component files the same as the components they represent with an `.jsx` extension so `CustomAlert.jsx`.

### CSS:
* We name CSS files the same as the component they belong to so the CSS file for the `Todo.jsx` component would be `Todo.css`.
* We name CSS classes using the BEM naming convention in the following manner:
  * `Componenent__inner-element`: So that for the `Todo.css` the rule styling the _delete button_ would be written as `Todo__delete-button`.

### Utils and API class:
* We name function belonging to the API class (used to make requests to the backend API) <[action][modelName]> so:
  * `getTodo`
  * `getTodos`
  * `addTodo`
  * `editTodo`
  * `deleteTodo`

## Back-end:

### Database:
* We name our database tables with singular and uppercase names: 
  * `Todo`
  * `Daily`
  * `Learning`
* We name our database table fields camelcased: `date`, `title`, `locationName`, `imageUrl`, etc.

### Routers:
* We create folders for different routes and give them model names: 
  * `/users`
  * `/todos`
  * `/events`

* We name our routers `<[CRUD action of the router][modelName]Router>` when importing them on server/app.js. 
  A router to add a new user todo would be named  `createTodoRouter`. 
* The exception is with _read_ actions: instead of calling a router say `readTodoRouter` to get all user's posts, it would be named `getTodoRouter`, so use _get_ instead.
* We names router files `<[CRUD action of the router][modelName]>.js` so:
  * `getTodo.js`
  * `createTodo.js` 
  * `updateTodo.js`
  * `deleteTodo.js`

### Endpoints:
* We name endpoints `/api/[modelNameInPlural]/[:id] (in case id required)` so for Learning models CRUD actions endpoints `/api/learnings/:id` would be used.


## End-to-end Tests:
* We divide tests between UI and API tests by separating into folders `/ui` and `/api` respectively.

### UI Tests:
* For UI tests we name test files `<[(functionality|component)to test].cy.js>` so a test for Login functionality test file would be `login.cy.js` and a test for Post functionality would be `post.cy.js`.
* For UI test cases are named using the `"should do X when input Y"` naming convention. So `"should login user when entering valid credentials"` for example.

### API Tests:
* For API tests we separate tests into CRUD actions. A test for Todo API endpoints would be:
  *  `create-todo.cy.js`.
  *  `read-todo.cy.js`.
  *  `update-todo.cy.js`.
  *  `delete-todo.cy.js`.


* For API tests cases are named `"<HTTP method> /api/<modelNameInPlural>/:id - should <CRUD action> a <modelName>"`. For Todo API test cases:
  * `"POST - /api/todos/:id - should create a todo when requesting with valid data"`
  * `"GET - /api/todos/ - should retrieve all existing todos"`
  * `"GET - /api/todos/:id - should retrieve a specific todo"`
  * `"PATCH - /api/todos/:id - should update a specific todo"`
  * `"DELETE - /api/todos/:id - should delete a specific todo"`






