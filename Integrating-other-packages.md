# Integrating react-router 

This requires version ^4.4.0 that is using the new context.

## Exposing the context as a reference
```
import { __RouterContext } from "react-router";

...

<Wprr.AddContextReference context={__RouterContext} referencePath={"context/react-router"}>
	<MyClass />
	...
</Wprr.AddContextReference>
```

## Getting the context in a base object

This examples gets the context from references and then does a history push.

```
let reactRouterContext = this.getReference("context/react-router");
reactRouterContext.history.push("/path/to/new/page");
```

## Navigate command in react router

`Wprr.commands.reactRouterNavigate`

Sends a push to the current react router history (hash or browser).

### Examples

Navigate to a url:

```
<Wprr.CommandButton commands={Wprr.commands.reactRouterNavigate("/path/to/page/")}>
	<div>Click me</div>
</Wprr.CommandButton>
```

Navigate to a url with state:

```
<Wprr.CommandButton commands={Wprr.commands.reactRouterNavigate({"pathname": "/path/to/page/", "state": {"exampleVariable": "Some value"}})}>
	<div>Click me</div>
</Wprr.CommandButton>
```