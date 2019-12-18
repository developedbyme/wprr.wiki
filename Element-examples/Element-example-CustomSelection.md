# Wprr.CustomSelection

Wprr.CustomSelection is a dropdown selection that can be styled in any way.

## Basic usage

Basic display of a selection that stores the value in an EditableProps.

```
<Wprr.EditableProps editableProps="pageId" pageId={0}>
	<Wprr.CustomSelection valueName="pageId" className="standard-selection full-width"
		buttonMarkup={
			<div className="custom-selection custom-selection-padding">
				<Wprr.FlexRow className="justify-between vertically-center-items small-item-spacing" itemClasses={["flex-resize", "flex-no-resize"]}>
					<div>
						<Wprr.Adjust adjust={Wprr.adjusts.labelFromOptions(Wprr.sourceReference("value"), Wprr.sourceReference("options"))}>
							{Wprr.text(null)}
						</Wprr.Adjust>
					</div>
					<Wprr.Image className="background-contain" src="chevron-large.svg" />
				</Wprr.FlexRow>
			</div>
		}
		optionSpacingMarkup={<div>
			<div className="spacing small" />
			<hr className="section-divider" />
			<div className="spacing small" />
		</div>}
		options={[
			{"value": 0, "label": this.translate("Nothing selected")},
			{"value": 1, "label": this.translate("Page 1")},
			{"value": 2, "label": this.translate("Page 2")}
		]}
	/>
</Wprr.EditableProps>
```

### Basic usage without being able to select the option "Nothing selected"

This example uses a filter chain in order to filter out the option with value 0, in the selection list. It still displays "Nothing selected" on the button before anything is selected.

**Create the filter chain**
```
this._filterOutZeroOption = Wprr.utils.FilterChain.create([
	Wprr.utils.filterPartFunctions.createFilterOutValues([0], "value")
]);
```

**Render the element**
```
<Wprr.EditableProps editableProps="pageId" pageId={0}>
	<Wprr.CustomSelection valueName="pageId" className="standard-selection full-width"
		buttonMarkup={
			<div className="custom-selection custom-selection-padding">
				<Wprr.FlexRow className="justify-between vertically-center-items small-item-spacing" itemClasses={["flex-resize", "flex-no-resize"]}>
					<div>
						<Wprr.Adjust adjust={Wprr.adjusts.labelFromOptions(Wprr.sourceReference("value"), Wprr.sourceReference("options"))}>
							{Wprr.text(null)}
						</Wprr.Adjust>
					</div>
					<Wprr.Image className="background-contain" src="chevron-large.svg" />
				</Wprr.FlexRow>
			</div>
		}
		optionSpacingMarkup={<div>
			<div className="spacing small" />
			<hr className="section-divider" />
			<div className="spacing small" />
		</div>}
		options={[
			{"value": 0, "label": this.translate("Nothing selected")},
			{"value": 1, "label": this.translate("Page 1")},
			{"value": 2, "label": this.translate("Page 2")}
		]}
		filterOptions={
			this._filterOutZeroOption
		}
	/>
</Wprr.EditableProps>
```