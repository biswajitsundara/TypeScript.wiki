Parameter decorators are used to modify the behavior of a method or class constructor based on its parameters. 
* A parameter decorator is a function that is applied to the parameter declaration of a method or constructor using the @ syntax. 
* The function receives three arguments: the target object, the name of the method or constructor, and the position/index of the parameter.

## Example
```js
type validatedParameter = {
  methodName: string,
  parameterIndex: number
}

const validatedParameters:validatedParameter[] = [];

function validateUserName(target: any, methodName: string, parameterIndex: number) {
  validatedParameters.push({
    methodName: methodName,
    parameterIndex: parameterIndex
  })
}

class UserService {
  createUser( @validateUserName userName: string) {
    console.log(`Creating user with username ${userName}`);
  }
}


const userService = new UserService();
userService.createUser("john.");
console.log(validatedParameters);

```

## Example
The below code is conceptually correct but for some reason it's not working.
```js
function validateUserName(target: Object, propertyKey: string, parameterIndex: number) {  
  const originalMethod = target[propertyKey];
  target[propertyKey] = function(...args: any[]) {
    const userName = args[parameterIndex];
    if (typeof userName !== 'string' || userName.length !== 8) {
      throw new Error(`Parameter at index ${parameterIndex} must be a string of exactly 8 characters`);
    }
    return originalMethod.apply(this, args);
  }
}

class UserService {
  createUser(@validateUserName userName: string) {
    console.log(`Creating user with username ${userName}`);
  }
}

const userService = new UserService();
// These should throw errors
  userService.createUser("john.");

// This should work
  userService.createUser("johndoe2");
}
```
