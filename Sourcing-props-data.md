Sourcing data is one of the [core concepts](https://github.com/developedbyme/wprr/wiki/Core-concepts#sourced-data) of Wprr.

Wprr can use SourceData objects as props in order to specify data that may or may not be available when the source was created. Wprr elements will resolve these sources for almost all props that they are using, but HTML element or elements from any other library.

## Resolving sources on any element

If you need to resolve sources on another element than a Wprr component, use a [higher order Wprr.Adjust](https://github.com/developedbyme/wprr/wiki/Adjusting-data-in-props) in order to have the resolved value passed on to the actual element.

```
<Wprr.RefereceInjection injectData={{"fieldName": "email", "style": {"width": 500}}}>
	<div>
		<Wprr.Adjust adjust={Wprr.adjusts.resolveSources("html-for", "style")} html-for={Wprr.sourceRefernece("fieldName")} style={Wprr.sourceRefernece("style")}>
			<label>Email</label>
		</Wprr.Adjust>
		<Wprr.Adjust adjust={Wprr.adjusts.resolveSources("name", "style")} name={Wprr.sourceRefernece("fieldName")} style={Wprr.sourceRefernece("style")}>
			<input />
		</Wprr.Adjust>
	</div>
</Wprr.RefereceInjection>
```

## Exceptions where props are not sourced

### Props used ahead of elmements render function

Children of the `Wprr.SelectionSection` element are evaluated before rendering and therefor will not have the correct tree structure in order to resolve the sources correctly. So you can't use sources for `data-section-name` or `data-default-section`.