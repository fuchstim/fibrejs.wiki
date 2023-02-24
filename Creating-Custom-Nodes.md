A core feature of the fibre_ engine is the ability to easily create custom logic nodes,
which can then be used to create complex rules in the editor.

Fundamentally, nodes consist of two parts: an executor function with the actual code the node contains,
and metadata describing the node's basic information, inputs, outputs, options,
etc to be used both for runtime validation and proper rendering in the editor.

A simple node could look as follows:

```typescript
import { BaseNode, Types, WrappedTypes } from '@fibrejs/engine';

import UsersModel from '../database/models/users';
import { TUserType, WUserType } from '../input-output-types/user';

type TNodeInputs = {
  userId: string,
};

type TNodeOutputs = {
  user: TUserType,
};

enum EAccountType {
  PERSONAL = 'personal',
  BUSINESS = 'business',
}

type TNodeOptions = {
  isActive: boolean,
  accountType: EAccountType
};

class GetUserNode extends BaseNode<TNodeInputs, TNodeOutputs, TNodeOptions> {
  constructor() {
    super({
      id: 'getUserNode',
      name: 'Get User',
      description: 'Retrieves a user based on its ID',

      defaultOptions: {
        isActive: true,
        accountType: EAccountType.PERSONAL,
      },
      options: [
        {
          id: 'isActive',
          name: 'User is Active',
          type: Types.Node.ENodeMetadataOptionType.INPUT,
          inputOptions: {
            type: WrappedTypes.EPrimitive.BOOLEAN,
          },
          validate: v => {
            if (typeof v === 'boolean') {
              return { valid: true, reason: null, };
            }

            return { valid: false, reason: 'Option value must be a boolean', };
          },
        },
        {
          id: 'accountType',
          name: 'Account Type',
          type: Types.Node.ENodeMetadataOptionType.DROP_DOWN,
          dropDownOptions: [
            { id: EAccountType.PERSONAL, name: 'Personal', },
            { id: EAccountType.BUSINESS, name: 'Business', },
          ],
          validate: v => {
            if (Options.values(EAccountType).includes(v)) {
              return { valid: true, reason: null, };
            }

            return { valid: false, reason: `${v} is not a valid option`, };
          },
        },
      ],

      inputs: [
        { id: 'userId', name: 'User ID', type: WrappedTypes.WStringType, },
      ],
      outputs: [
        { id: 'user', name: 'User', type: WUserType, },
      ],
    });
  }

  override async execute(inputs: TNodeInputs, context: Types.Node.TNodeExecutorContext<TOptions>): Promise<TNodeOutputs> {
    const user = await UsersModel.findOne({
      where: { 
        id: inputs.userId, 
        isActive: context.nodeOptions.isActive,
        type: context.nodeOptions.accountType,
      },
    });

    if (!user) { throw new Error(`User ${inputs.userId} could not be found`); }

    return WUserType.wrap(user);
  }
}
```

There's a lot going on here, so let's break it down.

### Basic Node Metadata

* `id`: A unique identifier for this node
* `name`: The name of this node, to be displayed in the editor
* `type`: Define whether this is an `ENTRY` or `EXIT` node (consumes rule inputs or produces rule outputs). Omit for all other nodes.
* `description`: A brief description of this node, to be displayed in the editor

### Node Options

To make nodes more reusable, fibre_ allows you to expose node configuration options in the editor. These can be defined as follows:

* `defaultOptions`: Default values for all option fields
* `options`: Array (or [contextual getter function](#contextual-getter-functions) returning array) of option fields
* `options[].id`: Option field ID, unique to the current node
* `options[].name`: Option field name, displayed in the editor
* `options[].type`: Option field type, either `INPUT` or `DROP_DOWN`
* `options[].inputOptions`: Only required for `INPUT` type option fields
* `options[].inputOptions.type`: Whether the input field is of type string, number, or boolean
* `options[].dropDownOptions`: Only required for `DROP_DOWN` type option fields
* `options[].dropDownOptions[].id`: Drop down value ID, unique to the current input field
* `options[].dropDownOptions[].name`: Drop down value name, displayed in the editor
* `options[].validate`: Function returning validator result for a given input, executed when saving,
loading, or executing an engine configuration

### Node Inputs and Outputs

To be able to properly render it in the editor, as well as validate its inputs and outputs, node interfaces must be declared as follows:

* `inputs`: Array (or [contextual getter function](#contextual-getter-functions) returning array) of node inputs
* `inputs[].id`: Input ID, unique to the current node
* `inputs[].name`: Input name, displayed in the editor
* `inputs[].type`: Input value type, read [Wrapped Types](https://github.com/fuchstim/fibrejs/wiki/Wrapped-Types) for more information

* `outputs`: Array (or [contextual getter function](#contextual-getter-functions) returning array) of node outputs
* `outputs[].id`: Output ID, unique to the current node
* `outputs[].name`: Output name, displayed in the editor
* `outputs[].type`: Output value type, read [Wrapped Types](https://github.com/fuchstim/fibrejs/wiki/Wrapped-Types) for more information

### Contextual getter functions

To allow for greater flexibility, instead of hard-coding node options, inputs, and outputs, fibre_ allows you to dynamically
generate them using contextual getter functions.

Read more about the node execution context [here](#node-execution-context)

**Example:**

```typescript
super({
  inputs: (context: TNodeExecutorContext<TNodeOptions>): TNodeMetadataInputOutput[] => {
    const baseInputs = [
      { id: 'userId', name: 'User ID', type: WrappedTypes.WStringType, },
    ];

    if(!context.nodeOptions.accountType === EAccountType.BUSINESS) {
      // If 'Business' account type is selected, create an additional node input
      baseInputs.push(
        { id: 'corporationNumber' , name: 'Corporation Number', type: WrappedTypes.WStringType, },
      )
    }

    return baseInputs;
  },
});
```

### Node Execution Context

The current node execution context is passed into both the executor function,
as well as the option / input / output getter function (if defined).

The execution context consists of the following:

* `isPreview`: boolean, whether the current execution is in preview-mode (e.g. in the editor)
* `executionId`: string, unique execution id
* `logger`: Logger instance, prefixed with current executor call stack
* `rules`: array, all rules currently registered on the engine
* `ruleSets`: array, all rule sets currently registered on the engine
* `callStack`: array, current executor call stack
* `ruleSet`: current rule-set, or undefined if rule is not executed as part of a rule-set
* `rule`: current rule
* `ruleStage`: current rule-stage
* `nodeOptions`: current configured node options
