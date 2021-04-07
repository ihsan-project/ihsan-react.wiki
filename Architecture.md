## React.js

Ihsan has adopted React as a foundational element of our software system. It is a mature framework and is used for many popular small and large applications without security or speed issues.

React's solution to SPA applications has the following components:
- [React Virtual DOM](https://programmingwithmosh.com/react/react-virtual-dom-explained/)
- [JSX](https://reactjs.org/docs/introducing-jsx.html) language that elegantly mixes JS and [conditional rendering](https://reactjs.org/docs/conditional-rendering.html)
- [One-way view binding](https://reactjs.org/docs/state-and-lifecycle.html) between component state and its render() function

## Redux & Saga

Redux and Saga introduce a lot of code into the system, called "boilerplate" code. That means that you have multiple files, and several lines to add when you want to add one extra state or action to the system.

That cost alone causes lots of people to avoid Redux if they can. And it is certainly possible to build a small-sized application without Redux, and medium-sized applications without Saga. And with new versions of React introducing competitive solutions like [Hooks and Context](https://blog.logrocket.com/use-hooks-and-context-not-react-and-redux/), the argument for Redux is becoming harder to make.

The debate is so strong that Redux's [second section of their documentation](https://redux.js.org/faq/general) helps you determine whether you really need them.

Ihsan is up for change when React Hooks and Contexts have matured beyond the state it is at the moment of writing this. For example, there's no visualization tool like Redux's Devtools available, and that becomes essential during development when you have an application complicated enough to need a solution like Redux.

And these debates don't seem to consider the power that Saga adds to Redux. 
- When you need to manage reactions based on multiple states changing at different times. 
- When you need to create a dependency chain of actions triggering other actions 
- When you need to conditionally switch between one network of actions and a different network of actions

Saga saves you from all the spaghetti code one would normally write to manage these things.

### Why we have Redux and Saga in this bootstrap

Here's our controversial opinion: The difference between small, medium, and large applications is just a "basic" feature away.

Everyone starts off thinking their application is going to be small and simple. And it remains small and simple, until one day it isn't. A simple function like a full-screen loading indicator suddenly has you scrambling for a solution for a global state that all your sub-components can access (hmm... maybe like a Redux store?). 

Waiting to update your app after two different actions and requests complete has you create 6 different states like `updatingWidget, didUpdateWidget, cancelUpdating...` and complex conditional statements in your `render` and `componentDidUpdate` functions. Or... maybe we can use Sagas?

We decided to include Redux and Saga in our bootstrap because you can always choose not to use them. But we have a bet that you will need it sooner than anyone thinks, and it will be available for you to use when you do.