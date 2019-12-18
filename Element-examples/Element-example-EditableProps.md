# Wprr.EditableProps

EditableProps takes initial props that can later be overridden with state data. The values will be passed on every child of the element.

## Basic example

```
<Wprr.EditableProps editableProps="exampleText">
	<Wprr.FormField valueName="exampleText" />
</Wprr.EditableProps>
```

### Basic example with an external storage

**Create the external storage**
```
this._externalData = new Wprr.utils.DataStorage();
```

**Render the element**
```
<Wprr.EditableProps editableProps="exampleText" externalStorage={this._externalData}>
	<Wprr.FormField valueName="exampleText" />
</Wprr.EditableProps>
```

### Basic example with injected external storage

```
<Wprr.ExternalStorageInjection initialValues={{"exampleText": ""}}>
	<Wprr.EditableProps editableProps="exampleText" externalStorage={this._externalData}>
		<Wprr.FormField valueName="exampleText" />
	</Wprr.EditableProps>
</Wprr.ExternalStorageInjection>
```

## Showing values outside of the element

By using an external storage you can have multiple elements changing the value, and multiple elements displaying/using the value.

```
<Wprr.ExternalStorageInjection initialValues={{"exampleText": ""}}>
	<div>
		<div>
			<Wprr.EditableProps editableProps="exampleText" externalStorage={Wprr.sourceReference("externalStorage")}>
				<Wprr.FormField valueName="exampleText" />
			</Wprr.EditableProps>
		</div>
		<div>
			<Wprr.ExternalStorageProps props="exampleText" externalStorage={Wprr.sourceReference("externalStorage")}>
				{Wprr.text(Wprr.sourceProp("exampleText"))}
			</Wprr.ExternalStorageProps>
		</div>
	</div>
</Wprr.ExternalStorageInjection>
```

### SetValue command operating directly on the external storage

```
<Wprr.ExternalStorageInjection initialValues={{"exampleText": ""}}>
	<div>
		<div>
			<Wprr.EditableProps editableProps="exampleText" externalStorage={Wprr.sourceReference("externalStorage")}>
				<Wprr.FormField valueName="exampleText" />
			</Wprr.EditableProps>
		</div>
		<div>
			<Wprr.ExternalStorageProps props="exampleText" externalStorage={Wprr.sourceReference("externalStorage")}>
				{Wprr.text(Wprr.sourceProp("exampleText"))}
			</Wprr.ExternalStorageProps>
		</div>
		<div>
			<Wprr.CommandButton commands={Wprr.commands.setValue(Wprr.sourceReference("externalStorage"), "exampleText", "Text set by button")}>
				<div>Set text to "Text set by button"</div>
			</Wprr.CommandButton>
		</div>
	</div>
</Wprr.ExternalStorageInjection>
```