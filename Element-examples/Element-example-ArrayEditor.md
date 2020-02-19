# Wprr.ArrayEditor

Wprr.ArrayEditor is a complex field that edits an array, where the data of each item can have any structure.

## Basic usage

Basic usage of a field that can edit an array. Add and remove buttons are added automatically. An external storage is used communicate between all `Wprr.EditableProps`.

The prop newItemTemplate is used for the structure when a new item is added to the array.

```
	let typeOptions = {
		"link": "Link",
		"lightBoxVideo": "Lightbox video",
	};
	
	let itemMarkup = <div>
		<div>{Wprr.translateText("Type")}</div>
		<Wprr.EditableProps editableProps={Wprr.source("combine", ["buttons.", Wprr.sourceReference("loop/array/index"), ".type"])} externalStorage={Wprr.sourceReference("externalStorage")}>
			<Wprr.Selection valueName={Wprr.source("combine", ["buttons.", Wprr.sourceReference("loop/array/index"), ".type"])} options={typeOptions} />
		</Wprr.EditableProps>
		<Wprr.EditableProps editableProps={Wprr.source("combine", ["buttons.", Wprr.sourceReference("loop/array/index"), ".url"])} externalStorage={Wprr.sourceReference("externalStorage")}>
			<Wprr.FormField valueName={Wprr.source("combine", ["buttons.", Wprr.sourceReference("loop/array/index"), ".url"])} />
		</Wprr.EditableProps>
	</div>;
	
	let newItemTemplate = {
		"type": "link",
		"url": ""
	};
	
	return <Wprr.ExternalStorageInjection>
		<Wprr.EditableProps editableProps="buttons" externalStorage={Wprr.sourceReference("externalStorage")}>
			<Wprr.ArrayEditor valueName="buttons" newItemTemplate={newItemTemplate} editItemMarkup={itemMarkup} />
		</Wprr.EditableProps>
	</Wprr.ExternalStorageInjection>;
```

## Basic usage including a switch for data in the array

Same example mas above, but depending of which type is selected different content can be shown.

```
	let typeOptions = {
		"link": "Link",
		"lightBoxVideo": "Lightbox video",
	};
	
	let itemMarkup = <div>
		<div>{Wprr.translateText("Type")}</div>
		<Wprr.EditableProps editableProps={Wprr.source("combine", ["buttons.", Wprr.sourceReference("loop/array/index"), ".type"])} externalStorage={Wprr.sourceReference("externalStorage")}>
			<Wprr.Selection valueName={Wprr.source("combine", ["buttons.", Wprr.sourceReference("loop/array/index"), ".type"])} options={typeOptions} />
			<Wprr.SelectSection selectedSections={Wprr.source("propWithDots", Wprr.source("combine", ["buttons.", Wprr.sourceReference("loop/array/index"), ".type"]))}>
				<div data-section-name="link">
					<Wprr.EditableProps editableProps={Wprr.source("combine", ["buttons.", Wprr.sourceReference("loop/array/index"), ".url"])} externalStorage={Wprr.sourceReference("externalStorage")}>
						<Wprr.FormField valueName={Wprr.source("combine", ["buttons.", Wprr.sourceReference("loop/array/index"), ".url"])} />
					</Wprr.EditableProps>
				</div>
				<div data-section-name="lightBoxVideo">
					<Wprr.EditableProps editableProps={Wprr.source("combine", ["buttons.", Wprr.sourceReference("loop/array/index"), ".url"])} externalStorage={Wprr.sourceReference("externalStorage")}>
						<Wprr.FormField valueName={Wprr.source("combine", ["buttons.", Wprr.sourceReference("loop/array/index"), ".url"])} />
					</Wprr.EditableProps>
				</div>
			</Wprr.SelectSection>
		</Wprr.EditableProps>
	</div>;
	
	let newItemTemplate = {
		"type": "link",
		"url": ""
	};
	
	return <Wprr.ExternalStorageInjection>
		<Wprr.EditableProps editableProps="buttons" externalStorage={Wprr.sourceReference("externalStorage")}>
			<Wprr.ArrayEditor valueName="buttons" newItemTemplate={newItemTemplate} editItemMarkup={itemMarkup} />
		</Wprr.EditableProps>
	</Wprr.ExternalStorageInjection>;
```

## Setting values in a WP admin block

Insead of using `Wprr.ExternalStorageInjection` and `Wprr.sourceReference("externalStorage")`, you can instead user the external storage for attributes `Wprr.sourceReference("wprr/wpBlockEditor/externalStorage")`.

```
	let typeOptions = {
		"link": "Link",
		"lightBoxVideo": "Lightbox video",
	};
	
	let itemMarkup = <div>
		<div>{Wprr.translateText("Type")}</div>
		<Wprr.EditableProps editableProps={Wprr.source("combine", ["buttons.", Wprr.sourceReference("loop/array/index"), ".type"])} externalStorage={Wprr.sourceReference("wprr/wpBlockEditor/externalStorage")}>
			<Wprr.Selection valueName={Wprr.source("combine", ["buttons.", Wprr.sourceReference("loop/array/index"), ".type"])} options={typeOptions} />
		</Wprr.EditableProps>
		<Wprr.EditableProps editableProps={Wprr.source("combine", ["buttons.", Wprr.sourceReference("loop/array/index"), ".url"])} externalStorage={Wprr.sourceReference("wprr/wpBlockEditor/externalStorage")}>
			<Wprr.FormField valueName={Wprr.source("combine", ["buttons.", Wprr.sourceReference("loop/array/index"), ".url"])} />
		</Wprr.EditableProps>
	</div>;
	
	let newItemTemplate = {
		"type": "link",
		"url": ""
	};
	
	return <Wprr.EditableProps editableProps="buttons" externalStorage={Wprr.sourceReference("wprr/wpBlockEditor/externalStorage")}>
		<Wprr.ArrayEditor valueName="buttons" newItemTemplate={newItemTemplate} editItemMarkup={itemMarkup} />
	</Wprr.EditableProps>;
```