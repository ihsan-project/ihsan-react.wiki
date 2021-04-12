## React.js

Ihsan has adopted React as a foundational element of our software system. It is a mature framework and is used for many popular small and large applications without security or speed issues.

React's solution to SPA applications has the following components:
- [React Virtual DOM](https://programmingwithmosh.com/react/react-virtual-dom-explained/)
- [JSX](https://reactjs.org/docs/introducing-jsx.html) language that elegantly mixes JS and [conditional rendering](https://reactjs.org/docs/conditional-rendering.html)
- [One-way view binding](https://reactjs.org/docs/state-and-lifecycle.html) between component state and its render() function

## Redux & Saga

Redux and Saga introduce a lot of code into the system, called "boilerplate" code. That means that you have multiple files, and several lines to add when you want to add one extra state or action to the system.

That boilerplate cost alone causes lots of people to avoid Redux if they can. And it is certainly possible to build a small-sized application without Redux, and medium-sized applications without Saga. And with new versions of React introducing competitive solutions like [Hooks and Context](https://blog.logrocket.com/use-hooks-and-context-not-react-and-redux/), the argument for Redux is becoming harder to make.

The debate is so strong that Redux's [second section of their documentation](https://redux.js.org/faq/general) helps you determine whether you really need them.

In contrast, React Hooks and Contexts require little boilerplate. So Ihsan has decided to include basic Redux and Saga setup in the bootstrap as an example. You can choose to get rid of it and use Hooks and Context instead.