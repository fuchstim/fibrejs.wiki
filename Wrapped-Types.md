To easily define, validate, and serialize node input and output types, fibre_ uses a concept called `Wrapped Types`.
Generally, wrapped types consist of two parts:

* Their native (`unwrapped`) shape and value
* Their `wrapped` shape and value, including validator and wrap / unwrap functions

### Built-in types

By default, fibre_ ships with a number of built-in types:

* Primitives: String, Number, Boolean
* Dates
* Generic Complex Types

### Defining a custom type
