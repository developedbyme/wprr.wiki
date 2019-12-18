Wprr uses 3 core concepts in order to facilitate communication between different components.

# References
References are variables that are passed down the component hierarchy with the react context. Each variable can be overridden at any level of the hierarchy tree.

[Instructions of how to use references](https://github.com/developedbyme/wprr/wiki/Using-references)

# Sourced data
In order to make components as reusable as possible, they can't put any requirements on which type of input they are using. Using sourced data as props let's you link any prop to either itself, other props, states, references or functions.

The value of the source is resolved when it is needed, which means that you can reference data that will be available in the future but doesn't yet exist.

### Examples of when data is not yet available

* When used in a markup that is a child of a Wprr.DataLoader
* When a markup is used in a loop and data from the current iteration needs to be displayed/used
* When a setting from higher up in the DOM needs to be referenced
* If you don't want to force the usage of a component to only use eiterh state or prop for a value.

### More information on sourcing data

[Using sourced data as props](https://github.com/developedbyme/wprr/wiki/Sourcing-props-data)

# Commands
A command can be compared to a callback function that is triggered at any event (eg. user interaction, loads, component lifecycle). It removes the need to create a new function for every interaction you want to implement.

A command can uses sourced data to get dynamic data at the time when the event is triggered.