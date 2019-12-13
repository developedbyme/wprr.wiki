# Upgrading to Wprr

## Steps to upgrade

_Mandatory steps_

* Upgrade the component

_Optional steps_

* Use the safe render function
* Use the &lt;wrapper&gt; element
* Upgrading to use sourced props

## Upgrading a react component

Changing inheritance from React.Component to Wprr.BaseObject, is all that is needed in order to upgrade to use functionality from Wprr.

### Original react version

```
import React from "react";

export default class MyComponent extends React.Component {
	
	constructor(props) {
		super(props);
	}
	
	render() {
		return <div>
			My component
		</div>;
	}
}
```
### Upgraded Wprr version

```
import Wprr from "wprr";

export default class MyComponent extends Wprr.BaseObject {
	
	constructor(props) {
		super(props);
	}
	
	render() {
		return <div>
			My component
		</div>;
	}
}
```

## Upgrading to safe render

Wprr comes with a safe rendering function that catches any error in the rendering function and outputs it on screen and in the console instead of breaking the whole application. Upgrading to using that only requires to change the render function to `_renderMainElement()`.

```
import Wprr from "wprr";

export default class MyComponent extends Wprr.BaseObject {
	
	constructor(props) {
		super(props);
	}
	
	_renderMainElement() {
		return <div>
			My component
		</div>;
	}
}
```

[More information about what you can do with the base object](https://github.com/developedbyme/wprr/wiki/Using-the-Wprr-base-object)

## Upgrading to use the wrapper element

By returning a &lt;wrapper&gt; element instead of any HTML element, you are giving the opportunity to set classes, style, name, id and interactions when using the class.

```
import Wprr from "wprr";

export default class MyComponent extends Wprr.BaseObject {
	
	constructor(props) {
		super(props);
	}
	
	_renderMainElement() {
		return <wrapper>
			My component
		</wrapper>;
	}
}
```

Can by used from the outside as `<MyComponent className="class-set-for-just-this-element" />`.

## Using sourced props

One of the [core concepts](https://github.com/developedbyme/wprr/wiki/Core-concepts) of Wprr is to use sourced props that can be resolved at runtime in order to specify data that may or may not yet be available.

### Original version: using props directly
```
import Wprr from "wprr";

export default class MyComponent extends Wprr.BaseObject {
	
	constructor(props) {
		super(props);
	}
	
	_renderMainElement() {
		return <wrapper>
			{this.props.exampleProps}
		</wrapper>;
	}
}
```

### Upgrade version: using sourced props
```
import Wprr from "wprr";

export default class MyComponent extends Wprr.BaseObject {
	
	constructor(props) {
		super(props);
	}
	
	_renderMainElement() {
		return <wrapper>
			{this.getSourcedProp("exampleProps")}
		</wrapper>;
	}
}
```