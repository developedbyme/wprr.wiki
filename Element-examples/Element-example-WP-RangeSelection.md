# Wprr.RangeSelection

Wprr.RangeSelection is a select box that loads a range of WordPress posts/pages/CPTs.

## Basic usage

Basic usage of a field that selects from all published pages.

```
	<Wprr.EditableProps editableProps="selectedPage">
		<Wprr.RangeSelection valueName="selectedPage" range="wprr/v1/range/page/default" />
	</Wprr.EditableProps>;
```

## Basic usage, with custom styling

Same as above, but using a `Wprr.CustomSelection` in order to control styling. [More info on how to use Wprr.CustomSelection](./Element-example-CustomSelection)

```
	<Wprr.EditableProps editableProps="selectedPage">
		<Wprr.RangeSelection valueName="selectedPage" range="wprr/v1/range/page/default">
			<Wprr.CustomSelection />
		</Wprr.RangeSelection>
	</Wprr.EditableProps>;
```

## Setting values in a WP admin block

Use the external storage for attributes `Wprr.sourceReference("wprr/wpBlockEditor/externalStorage")` in order to save data to the block.

```
	<Wprr.EditableProps editableProps="selectedPage"  externalStorage={Wprr.sourceReference("wprr/wpBlockEditor/externalStorage")}>
		<Wprr.RangeSelection valueName="selectedPage" range="wprr/v1/range/page/default" />
	</Wprr.EditableProps>;
```