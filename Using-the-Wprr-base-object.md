# Extending the Wprr.BaseObject

**Example class**
```
import React from "react";
import Wprr from "wprr";

export default class MyClass extends Wprr.BaseObject {
	constructor(aProps) {
		super(aProps);
	}
	
	_renderMainElement() {
		return <div>Example of extending Wprr.BaseObject</div>;
	}
}
```

# Functionality
## Preparing a render
Use the `_prepareRender()` function in order to operations that needs to happen before each render.

### Preparing the initial render
Since `componentWillMount()` is depreciated, Wprr provides a function `_prepareInitialRender()` that is triggered before the first render. Use this function if you need to use references in order to set an initial state.

### Setting state during render
Setting state in the `render()` function is causing warnings in react. Since `_prepareInitialRender()` and `_prepareRender()` is triggered during a render Wprr is overriding the default `setState()` functionality and are manipuliating the raw state object during sending it to react. If this is an allowed way of working, nobody knows.

## Safe rendering
By using the `_renderMainElement()` function instead of `render()` will be safe for any error that is thrown.

The error encounted will be printed both in the console and in the dom.

*Why not using the ErrorBoundary?*

We want to be able to debug and see the props set on each element all the way down to the crash in order to find out which data caused the problems.

## Wrapper element
Returning a special element `<wrapper>` will use element type and the specified class names. By using this element you will give the possibitlity to add additional classes and override the element type.

**Example**
```
_renderMainElement() {
	return <wrapper>
		<MyClass />
		...
	</wrapper>;
}
```

**Example of setting the main element type and class names**
```
constructor(aProps) {
	super(aProps);
	
	this._mainElementType = "span";
	
	this._addMainElementClassName("test-class");
	this._addMainElementClassName("another-class");
}
```

Will cause `<wrapper>Lorem ipsum...</wrapper>` to render as `<span class="test-class another-class">Lorem ipsum...</span>`

# Getting variables

## Getting a sourced prop

A sourced prop is a prop that can be linked to props, states, references or functions. This is how you resolve them within a class inheriting from Wprr.BaseObject.

Getting a sourced prop:
`this.getSourcedProp("propName")`

Getting a sourced prop with a default value:
`this.getSourcedPropWithDefault("propName", defaultValue)`

## Getting references

References are variables passed down with the react context functionality. This is how you access them within a class inheriting from Wprr.BaseObject.

Get a reference:
`this.getReference("path/to/reference")`

Get a reference, but do not emit warning if it doesn't exist:
`this.getReferenceIfExists("path/to/reference")`