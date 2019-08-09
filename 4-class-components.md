# Class Components


In the previous workshop we used Functional components, basic building blocks of React. React has two main types of components: functional and class.

Lets look at the different forms:

Functional:
```jsx
const Name = props => {
  return <p>{props.firstName}</p>
}
```

Class:
```jsx
class Name extends React.Component {
  render() {
    return <p>{this.props.firstName}</p>
  }
}
```

The biggest difference is that Class components have "state" and "lifecycle hooks".

**State** is local storage, held withing a component.

**Lifecycle hooks** are events or moments in the creation and usage of components, as they are loaded by other components etc.

So, how to choose? Try to use functional components for presentational aspects of your project, and class components where some logic is required, or you need to use state.

> Breaking news, functional components can now use state and hooks too... stay tuned for workshop update.

---

## Exercise 1) Create a class component

Let's build a toy app using class components, and use local state.

If your app from previous workshops is still running, end it in the terminal with Control-C

Get back into your sandbox directory, make a new toy app and start it. Also, open your app code in your IDE.

```sh
cd ~/sandbox
npx create-react-app react-state
cd react-state
yarn start
```

Create a new `Name.js` file in `src` and make the new Name class component.

1. We begin with importing React, so we get access to the fun React library.
2. Then we define the **class**, and **extend** the features of the `React Component` class.
3. Inside the **Name** class, we start by initialising the local state object, giving whatever default parameters we want. In this example, the state object is being set to having a parameter called "name" with a starting value "hello".
4. `ComponentDidMount` is a **lifecycle hook** which will be run when this Name component is mounted (eg loaded by another component). In this example, the state is updated to combine the word "hi" with the `firstName` prop that is passed into this component. Note that we don't set the state object directly, but use the `setState` function.
5. The `render` function is drawn when the component is mounted, and it writes the state name value in a paragraph tag.
6. Then we export the class so that it can be imported elsewhere.

```jsx
import React from 'react'

class Name extends React.Component {

  state = {
    name: "hello"
  }

  componentDidMount() {
    this.setState({ name: "hi " + this.props.firstName })
  }

  render() {
    return <p>{this.state.name}</p>
  }
}
export default Name
```


---

## Exercise 2) Importing the class component

This is done the same way we do with functional components, so open `App.js` and import the `Name` component. Then add it to the JSX that is rendered (rip out all the other stuff that was there).

```jsx
import React from 'react'
import Name from './Name'
import './App.css'

function App() {
  return (
    <div className="App">
      <header className="App-header">
        <Name firstName="baby" />
        <Name firstName="shark" />
      </header>
    </div>
  )
}
export default App
```


---

### Further reading

[More detail about different types of components.](
https://itnext.io/react-component-class-vs-stateless-component-e3797c7d23ab?gi=989241743452)

[Functional components](https://scrimba.com/p/p7P5Hd/c4eWZu8)

[State](https://reactjs.org/docs/state-and-lifecycle.html)


[Class vs functional/stateless](https://itnext.io/react-component-class-vs-stateless-component-e3797c7d23ab?gi=989241743452)

[Understanding components](https://medium.com/the-andela-way/understanding-react-components-37f841c1f3bb)

[Components and Props](https://reactresources.com/topics/components-and-props)
