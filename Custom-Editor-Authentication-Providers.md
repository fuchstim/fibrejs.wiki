A custom authentication provider allows you to secure the fibre_ editor behind a method of authentication of your choosing.
The fibre_ editor exposes an abstract class, of which only a single method must be implemented:

```typescript
import { Request, } from 'express';
import { AuthenticationProvider, TAuthenticatedUser, } from '@fibre/editor';

class CustomAuthenticationProvider extends AuthenticationProvider {
  override getUser(request: Request): TAuthenticatedUser {
    return {
      id: 'unique_user_id',
      name: 'John Doe',
      avatarUrl: 'https://gravatar.com/avatar/2caf620cb1086d400ad07a42c256aa1a',
    };
  }
}

```