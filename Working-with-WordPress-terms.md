# Working with WordPress terms

## API calls

`/wp-json/wprr/v1/taxonomy/{taxonomy}/terms` will give you a list of all the terms in a taxonomy.

## Util for working with terms

`Wprr.utils.wpTerms` has different functions to work with terms from WordPress.

### Getting a subtree of terms

This example will select all the children of the term with slug "example"

```
let terms = [...]; //Terms is an array loaded from the API
let hierarchyTerms = Wprr.utils.wpTerms.getHierarchTerms(terms);
let childHierarchyTerms = Wprr.utils.wpTerms.getSubtreeFromHierarchTerms("example", hierarchyTerms);
```