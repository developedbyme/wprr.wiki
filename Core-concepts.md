Wprr uses 3 core concepts in order to facilitate communication between different components.

# References
References are variables that are passed down the component hierarchy with the react context. Each variable can be overridden at any level of the hierarchy tree.

[Instructions of how to use references](https://github.com/developedbyme/wprr/wiki/Using-references)

# Sourced data
In order to make components as reusable as possible, they can't put any requirements on which type of input they are using. Using sourced data as props let's you link any prop to either itself, other props, states, references or functions.

The value of the source is resolved when it is needed, which means that you can reference data that will be available in the future but doesn't yet exist.

[Using sourced data as props](https://github.com/developedbyme/wprr/wiki/Sourcing-props-data)

# Commands
A command can be compared to a callback function that is triggered at any event (eg. user interaction, loads, component lifecycle). It removes the need to create a new function for every interaction you want to implement.

A command can uses sourced data to get dynamic data at the time when the event is triggered.