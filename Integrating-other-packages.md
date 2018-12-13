# Integrating react-router 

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
```
let reactRouterContext = this.getReference("context/react-router");
reactRouterContext.history.push("/path/to/new/page");
```

## Navigate command in react router
```
<Wprr.CommandButton commands={Wprr.commands.reactRouterNavigate("/path/to/page/")}>
	<div>Click me</div>
</Wprr.CommandButton>
```