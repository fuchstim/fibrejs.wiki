A core feature of the fibre_ engine is the ability to easily create custom logic nodes, which can then be used to create complex rules in the editor.

Fundamentally, nodes consist of two parts: an executor function with the actual code the node contains, and metadata describing the node's basic information, inputs, outputs, options, etc to be used both for runtime validation and proper rendering in the editor.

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

type TNodeOptions = {
  isActive: boolean,
};

class GetUserNode extends BaseNode<TNodeInputs, TNodeOutputs, TNodeOptions> {
  constructor() {
    super({
      id: 'getUserNode',
      name: 'Get User',
      description: 'Retrieves a user based on its ID',

      defaultOptions: {
        isActive: true,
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
      where: { id: inputs.userId, isActive: context.nodeOptions.isActive, },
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
* `description`: A brief description of this node, to be displayed in the editor


### Node Options
