# Query strings

Adding query string variables as a prop on any element.

```
<Wprr.QueryStringParameters parameters="id,section">
	<MyClass />
	...
</Wprr.QueryStringParameters>
```

That code will generate `<MyClass id="3" section="start" />` for the query string `?id=3&section=start`