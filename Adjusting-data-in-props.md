Wprr is using a large number of higher order components in order to manipulate data for props outside of components in order to keep componenets as reusable as possible.

# Adding props to elements
## Adding props
Wrapping any element in a `Wprr.AddProps` element will pass on all the props defined on it to the next level elements.

Example:

```
<Wprr.AddProps extraProp="Some value">
	<MyClass prop1="Some other value" />
	...
</Wprr.AddProps>
```

which will be the equivalent of `<MyClass prop1="Some other value" extraProp="Some value" />`

## Removing props
React will give you warnings for props that it doesn't recognise on HTML-elements. You can filter them with the adjust function `Wprr.adjusts.removeProps()` which takes a list of prop names.

Example:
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
You can adjust any prop by using the element `Wprr.Adjust`.