Wprr is using a large number of higher order components in order to manipulate data for props outside of components in order to keep componenets as reusable as possible.

# Adding props to elements
## Adding props
Wrapping any element in a `Wprr.AddProps` element will pass on all the props defined on it to the next level elements.

**Example:**

```
<Wprr.AddProps extraProp="Some value">
	<MyClass prop1="Some other value" />
	...
</Wprr.AddProps>
```

which will be the equivalent of `<MyClass prop1="Some other value" extraProp="Some value" />`

### Overriding props
Every prop passes down with Wprr will override props specified on the element.

**Example of overriding a prop**
```
<Wprr.AddProps prop1="Value set with add props">
	<MyClass prop1="Value specified on element" />
	...
</Wprr.AddProps>
```

will give the equivalent of `<MyClass prop1="Value set with add props" />`

## Removing props
React will give you warnings for props that it doesn't recognise on HTML-elements. You can filter them with the adjust function `Wprr.adjusts.removeProps()` which takes a list of prop names.

**Example:**
```
<Wprr.AddProps title="Some title" extraProp="Some value"  prop1="Some other value">
	<MyClass />
	<Wprr.Adjust adjust={Wprr.adjusts.removeProps("prop1,extraProp")}>
		<div>Div with attribute title, but without attributes for prop1 and extraProp</div>
	</Wprr.Adjust>
	...
</Wprr.AddProps>
```

# Adjusting data
You can adjust any prop by using the element `Wprr.Adjust`. It can take a single or multiple adjust functions that are executed in the order that they are added.

## Custom adjust functions
An adjust function can manipulate any prop before it's passed on to the next element. It is a function that takes 2 parameters (the object with the props, and the object that is performing the adjust).

**Example of function that adds a prefix to the prop id:**

```
addPrefix(aData, aElement) {
	
	aData["id"] = "item-" + aData["id"];
	
	return aData;
}
```

**Example of applying the addPrefix adjust function:**

```
<Wprr.Adjust adjust={addPrefix} id={3}>
	<MyClass />
</Wprr.Adjust>
```

which will be the equivalent of `<MyClass id="item-3" />`

**Example of applying multiple adjust function:**

```
addPrefix(aData, aElement) {
	
	aData["id"] = "item-" + aData["id"];
	
	return aData;
}

addSuffix(aData, aElement) {
	
	aData["id"] = aData["id"] + "-suffix";
	
	return aData;
}

<Wprr.Adjust adjust={[addPrefix, addSuffix]} id={3}>
	<MyClass />
</Wprr.Adjust>
```

which will be the equivalent of `<MyClass id="item-3-suffix" />`