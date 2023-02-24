A custom authentication provider allows you to secure the fibre\_ editor behind a method of authentication of your choosing.
The fibre_ editor exposes an abstract class, of which only a single method must be implemented:

```typescript
import { Request, } from 'express';
import { AuthenticationProvider, TAuthenticatedUser, } from '@fibre/editor';

class CustomAuthenticationProvider extends AuthenticationProvider {
  override async getUser(request: Request): TAuthenticatedUser {
    const authToken = request.header('authorization');

    const authenticatedUser = await validateAuthToken(authToken);
    if(!authenticatedUser) {
      throw new Error('Invalid authentication');
    }

    return {
      id: authenticatedUser.id,
      name: authenticatedUser.name,
      avatarUrl: authenticatedUser.avatarUrl,
    };
  }
}

```
