# Extending the Wprr.BaseObject

Example class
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

# Getting variables

## Getting a sourced prop

A sourced prop is a prop that can be linked to props, states, references or functions. This is how you resolve them within a class inheriting from Wprr.BaseObject.

Getting a sourced prop:
`this.getSourcedProp("propName")`

Getting a sourced prop with a default value:
`this.getSourcedPropWithDefault("propName")`

## Getting references

References are variables passed down with the react context functionality. This is how you access them within a class inheriting from Wprr.BaseObject.

Get a reference:
`this.getReference("path/to/reference")`

Get a reference, but do not emit warning if it doesn't exist:
`this.getReferenceIfExists("path/to/reference")`