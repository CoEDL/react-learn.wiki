# Terms that need to be explained.

The linked `JS Bin` code examples work best in Chrome or Firefox.


### component

### state

### props

### properties

### object property value shorthand
[Run this](https://jsbin.com/vuyocad/edit?js,console)
```js
const name = "ben"
const diet = "anything"
// regular way
let person = {"name":name, "diet":diet}
// shorthand way
person = {name, diet}
console.log(person)
```

### object spread
This is a concise way to clone an object, particularly handy when you want a copy of an object, but change one or more of its properties. [Run this](https://jsbin.com/miqisur/edit?js,console)

```js
const person = {
  name: "ben",
  location: "beach",
  diet: "cabbage"
}

const newPerson = { ...person, diet: "bananas" }

console.log(person)
console.log(newPerson)
```

### synchronous, asynchronous

### tag
A tag is a bit of HTML code that provides structure to content. Tags are (generally) written in matching pairs of opening and closing parts, and they can have extra *attributes* and *values*. Here's an example of a paragraph tag.
```html
<p>some content goes between the tags</p>
```

This paragraph tag has an *attribute* named *class* which has a *value* of *important*.
```html
<p class="important">some content</p>
```

