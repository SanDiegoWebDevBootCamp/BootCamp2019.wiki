# Tuesday

* Homework Review - React Tutorial Tic-Tac-Toe Game
* Review what we have learned so far
  * [structure](https://javascript.info/structure)
    * statements
    * assignment
    * comments
  * [const vs var vs let](https://tylermcginnis.com/var-let-const/)
    * scope - global, function, block
  * [type](https://javascript.info/types)
    * number
    * string
    * boolean
    * undefined
    * object
  * [logical operators](https://javascript.info/logical-operators)
    * && - AND
    * || - OR
    * ! - NOT
  * conditional statements
    * [if-else](https://javascript.info/ifelse)
  * control statements
    * [for loop](https://javascript.info/while-for#the-for-loop)
  * [function](https://javascript.info/function-basics)
    * declaration
    * parameters
    * invocation
  * module, import, export
  * readability/maintainability

* More Javascript Fundamentals
  * passing object as a parameter
    * [destructuring](https://javascript.info/destructuring-assignment)
    * [spread operator](https://javascript.info/rest-parameters-spread-operator)
  * passing function as a parameter
  * [callback function](https://codeburst.io/javascript-what-the-heck-is-a-callback-aba4da2deced)
  * [promise](https://javascript.info/promise-basics)


# Thursday

* Javascript Fundamental - Exercise
  * Write Starbucks application
    * barista module
       1. Receive an order (using promise)
       2. Calculate how long the preparation would take (using random number generator)
       3. Double the time for "grande" and triple the time for "vente" order.
       4. if order is for "latte", reject the order because you are out of milk
       5. Otherwise, prepare (for however long) and fulfill the order (resolve)
    * customer module
       1. Place an order
          * type can be "espresso", "latte", "americano"
          * size can be "tall", "grande", "vente"
       2. Wait for an order
       3. When order is completed, drink it (by console.log)!

* More Javascript fundamental
  * [Class](https://javascript.info/class)
    * Object
    * [Constructor](https://javascript.info/class#not-just-a-syntactic-sugar)
    * [private variables](https://javascript.info/class#getters-setters-other-shorthands)
  * Function
    * [arrow function](https://javascript.info/arrow-functions)

* Homework
  * Extend your Starbucks application
  * Add Cashier
    * Cashier receives the order and pass it to barista
    * Cashier calculates the price
    * Forward promise from barista to the customer, along with the receipt (price)

# Sunday

* Homework Review

* Functions and modules Excercise

* [React/JSX](https://reactjs.org/)
  * React fundamentals
    * jsx
    * [props](https://reactjs.org/docs/components-and-props.html)
    * [state](https://reactjs.org/docs/state-and-lifecycle.html)
    * [component](https://codeburst.io/react-js-understanding-functional-class-components-e65d723e909)
      * functional component
      * class component
  * [Create-React-App](https://github.com/facebook/create-react-app)
  * Deploy your CRA-based app to Netlify
    * Create a repo on your github account
    * push your app to git
    * enable continuous delivery on Netlify
    * change your app and see it being deployed

* Projects
  * Team Project
    * Instagram clone
  * Individual Project

* Homework
  * Write calculator app and host it on your netlify domain
    * You may reference existing implementations but try to do everything on your own as much as possible.
    * addition
    * subtraction
    * multiplication
    * division
    * =
    * Extra credit - use [Material UI](https://material-ui.com/) to make your website look good!
