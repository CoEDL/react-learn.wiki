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

The biggest difference is that Class components have "state" and "lifecycle hooks". How to choose? Try to use functional components for presentational aspects of your project, and class components where some logic is required, or you need to use state.

> Breaking news, functional components can now use state and hooks too... stay tuned for workshop update.

Let's build the toy app using class components, and add an input that uses local state.





---

### Further reading

[More detail about different types of components.](
https://itnext.io/react-component-class-vs-stateless-component-e3797c7d23ab?gi=989241743452)

[Functional components](https://scrimba.com/p/p7P5Hd/c4eWZu8)