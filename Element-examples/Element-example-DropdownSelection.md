# Wprr.DropdownSelection

Wprr.DropdownSelection is a dropdown menu that can support custom button and custom layouts in the selection.

## Basic usage

Basic display of a dropdown menu.

```
<Wprr.EditableProps editableProps="open" open={false}>
	<Wprr.DropdownSelection className="custom-dropdown">
		<Wprr.MarkupPlacement placement="button">
			<div className="cursor-pointer">
				Markup for the button
			</div>
		</Wprr.MarkupPlacement>
		<Wprr.MarkupPlacement placement="overlay">
			<div className="drop-down-menu-border standard-box-padding">
				The content showing in the overlay
			</div>
		</Wprr.MarkupPlacement>
	</Wprr.DropdownSelection>
</Wprr.EditableProps>
```

## Basic usage by making a self-contianed

This is the same example as above, but using the createSelfContained function in order to generate the react elements

```
Wprr.DropdownSelection.createSelfContained(
	<div className="cursor-pointer">
		Markup for the button
	</div>,
	<div className="drop-down-menu-border standard-box-padding">
		The content showing in the overlay
	</div>,
	{"className": "custom-dropdown"}
)
```

## Close the dropdown after selection

By using the command `Wprr.commands.setValue(Wprr.sourceReference("value/open"), "open", false)` to set the open state of the editable props parent will close the popup.

```
Wprr.DropdownSelection.createSelfContained(
	<div className="cursor-pointer">
		Markup for the button
	</div>,
	<div className="drop-down-menu-border standard-box-padding">
		<Wprr.CommandButton commands={[
			Wprr.commands.alert("Clicked"),
			Wprr.commands.setValue(Wprr.sourceReference("value/open"), "open", false)
		]}>
			<div>Alert and close</div>
		</Wprr.CommandButton>
	</div>,
	{"className": "custom-dropdown"}
)
```

## Troubleshooting
### Overlay doesn't show when button is clicked

It's most likely that the tween update function isn't running. It is started when the global wprr object is created. Make sure that object has been created at the start of the code.

```
let globalWprr = new Wprr();
globalWprr.addGlobalReference(window);
```
