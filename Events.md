Events are the internal history on the server and are used to offer event specific, type-safe entry points into an action. An event keeps track of what happened and what is important to that specific action. 

A very basic event is CreatureDamageTaken. It might look like this:
`Event: CreatureDamageTaken`
 `Amount: 2`
 `Source: Card X`
 `Target: Card Y`
When handling an event it is therefore possible to use the provided, event-specific information.
