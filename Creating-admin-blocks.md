# Creating admin blocks

## Storing data

Block attributes can be stored by using the externalStorage that is injected as "wprr/wpBlockEditor/externalStorage"

```
<Wprr.EditableProps editableProps="example" externalStorage={Wprr.sourceReference("wprr/wpBlockEditor/externalStorage")}>
	<Wprr.FormField fieldName="example" />
</Wprr.EditableProps>
```

### Selecting a term

This example generates a combobox and stores the id of the selected term. We are only looking for terms that are children of the term with slug "country" in the taxonomy "dbm_relation".

```
<Wprr.EditableProps editableProps="selectedCountry" externalStorage={Wprr.sourceReference("wprr/wpBlockEditor/externalStorage")}>
	<Wprr.TermSelection valueName="selectedCountry" taxonomy="dbm_relation" subtree="country" noSelectionLabel={Wprr.sourceTranslation("Choose country")} />
</Wprr.EditableProps>
```

Here is the same example but instead of storing the id, the slug will be stored.

```
<Wprr.EditableProps editableProps="selectedCountry" externalStorage={Wprr.sourceReference("wprr/wpBlockEditor/externalStorage")}>
	<Wprr.TermSelection valueName="selectedCountry" taxonomy="dbm_relation" valueField="slug" subtree="country" noSelectionLabel={Wprr.sourceTranslation("Choose country")} />
</Wprr.EditableProps>
```