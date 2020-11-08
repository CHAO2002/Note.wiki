# Key Concepts
* **React will handle DOM**
* **Build website with as much as independent components**
* **Unidirectional data flow**
* * It is forbidden to edit state without calling setState function
* **Lifting State Up**
* * Lift any shared state up to their closest common ancestor.
This way, one state can be shared between multiple child components by passing them down via props

# Key Rules
* **Decide on Components**
* **Decide the state and where it lives**
* **What changes when state changes**
* Naming file with it's purpose and file type in the end.

# Life Cycles
## Mounting
1. Constructor
1. Render
1. React updates DOM and refs
1. componentDidMount

## Updating
1. New props / setState() / forceUpdate()
1. *shouldComponentUpdate: work as filter to allow update only pass the requirement.
1. Render
1. React updates DOM and refs
1. componentDidUpdate

## Unmounting
1. componentWillUnmount

# Structure Related
* Key is important to React for distinguishing in component list.
* JSX usage function is named with lower camel case.

# Component types
## Function
* Simple and reduce the line of codes
* Arrow function
* Any parameter will store in props variable or can be destructured to specific value(ES6).

## Class
* Capable to edit every steps in the life cycle of React.
* Render function must be implemented and return JSX content if there is the need to display.
* JavaScript expression within curly brackets

# State related
* setState is a asynchronous function call.
* If there are props or states will be used to update in setState, make sure use the function syntax instead of passing only object. `52. Asynchronous setState`
* After calling super in constructor, every steps in the life cycle will be bind with context(state).
* If there is the need to custom function with context:
* * Calling bind function to custom function in constructor. EX: `this.handleChange = this.handleChange.bind(this);`
* * **lexical scope** (also called static scope): 
With arrow function, the scope will be assigned as the same place which arrow function is used.
* Don't call a function when it is used in event handler.

### Reference
### Note

## React
### Reference
* [Learning React - github](https://github.com/kdchang/reactjs101)
* [Learning React - ithelp](https://ithelp.ithome.com.tw/users/20106935/ironman/1651)
### Note
* Component
* State
* Props
* React Hook
* React Router

## Redux
### Reference
### Note
* Reducer
* Store

## Context
### Reference
### Note

## Axios
### Reference
### Note