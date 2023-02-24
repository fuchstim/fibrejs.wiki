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

```typescript
import { WrappedTypes } from '@fibrejs/engine';

// Define native type (field type = native type)
type TUserType = {
  id: string, // Native type of wrapped string
  username: string,
  createdAt: Date, // Native type of WDateType
};

// Define wrapped type (field type = wrapped type)
type TWrappedUserType = {
  id: string, // Primitives (string / number / boolean) share the same native and wrapped type
  username: string,
  createdAt: WrappedTypes.TDateType, // Wrapped type of WDateType
};

// Create wrapped user type
const WUserType = new WrappedTypes.WrappedComplex<TUserType, TWrappedUserType>({
  id: 'USER', // Type ID must be unique globally
  name: 'User', // Name, displayed in editor
  fields: { // Fields, using wrapped types, used for validation, wrapping, unwrapping, and display in the editor
    id: WrappedTypes.WStringType,
    username: WrappedTypes.WStringType,
    createdAt: WrappedTypes.WDateType,
  },
  // optional: custom wrap, unwrap, and validate methods
})

```
