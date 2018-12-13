# What is a reference?

A references is a variable that is exposed to the whole subtree of elements by using the React context. A reference can be overridden at any step of the tree.

## Side effects
All references are stored by the class `ReferenceHolder` which is passed down by the context, and therefore won't trigger a render if you change any values after the initial render.

The references are assumed to no change during the lifecycle of the subtree elements. If you need to change you have to do a new mount by changing the key of the element, or call the forceUpdate, in order to be sure that all the elements have the new reference.

# Using references
## Injecting a reference

Use the class `Wprr.ReferenceInjection` to add a reference to all subtree elements.

Example:

```
<Wprr.ReferenceInjection injectData={{
	"exampleVariable": "Some value",
	"path/to/someOtherVariable": "Some other value"
}}>
	<MyClass />
	...
</Wprr.ReferenceInjection>
```

### Sourcing data to inject

The prop `injectData` can be sourced as either a whole object or as individual variables.

Example of the whole object sourced:

```
<Wprr.ReferenceInjection injectData={Wprr.sourceProp("customData")} customData={{
	"exampleVariable": "Some value",
	"path/to/someOtherVariable": "Some other value"
}}>
	<MyClass />
	...
</Wprr.ReferenceInjection>
```

Example of a single variable sourced:

```
<Wprr.ReferenceInjection customData="Some value" injectData={{
	"exampleVariable": Wprr.sourceProp("customData"),
	"path/to/someOtherVariable": "Some other value"
}}>
	<MyClass />
	...
</Wprr.ReferenceInjection>
```

## Getting a reference
### Getting a reference in a base object

A reference can be retreived at time of the lifecycle of the element except for in the contructor. If you need to get a reference to set a state before the first render, you should use the function `_prepareInitialRender`.

Example:

```
let exampleVariable = this.getReference("exampleVariable");
let someOtherVariable = this.getReference("path/to/someOtherVariable");
```

### Sourcing a reference

The class must use `this.getSourcedProp("propName")` instead of `this.props.propName` in order to resolve the source.

Example:

```
<MyClass prop1={Wprr.sourceReference("exampleVariable")} prop2={Wprr.sourceReference("path/to/someOtherVariable")} />
```

Example with an element that doesn't use getSourcedProp:

```
<Wprr.Adjust adjust={Wprr.adjusts.resolveSources("name")} name={Wprr.sourceReference("exampleVariable")}>
	<div>Div that has attribute title set</div>
</Wprr.Adjust>
```