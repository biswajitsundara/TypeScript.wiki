The method decorator is a function that can be applied to a class method
* which allows you to modify the behavior of the method or add metadata to it.
* For method, accessor, or property decorators, the decorator function takes three parameters
* the target object (for instance methods, this will be the class prototype), 
* the name of the property being decorated, and the property descriptor.

## Example
```js
function myMethodDecorator(
  target: any,
  propertyKey: string,
  descriptor: PropertyDescriptor
) {
  console.log(
    `Decorating method ${propertyKey} of class ${target.constructor.name}`
  );
  descriptor.value = function () {
    console.log(
      `Executing method ${propertyKey} with arguments ${JSON.stringify(
        arguments
      )}`
    );
  };
}

class MyClass {
  @myMethodDecorator
  myMethod(arg1: string, arg2: number) {
    console.log(`Executing myMethod with arguments ${arg1} and ${arg2}`);
  }
}


export function app(){
  const myObj = new MyClass();
  myObj.myMethod("foo", 42); //prints the decorating method contents
}
```
* The `myMethodDecorator` function is a method decorator that logs a message before and after the method is executed. 
* It is applied to the myMethod method of the MyClass class using the @myMethodDecorator syntax.
* When the myMethod method is called on an instance of MyClass, the method decorator is executed before the method itself. 
* In this case, it logs a message to the console indicating that the method is being decorated.
* It then modifies the method descriptor to replace the original method implementation with a new one that also logs a message when it is executed. 
* Finally, it returns the modified descriptor, which is used to define the new method.
* When the modified myMethod method is called, it logs a message to the console indicating that it is being executed, 
* along with the values of its arguments. It then calls the original method implementation with the same arguments.
* Method decorators can be used for a variety of purposes, such as implementing caching, logging, authentication, or other cross-cutting concerns.

## Example
```js
function calculate(
  target: any,
  propertyKey: string,
  descriptor: PropertyDescriptor
) {
  const originalMethod = descriptor.value;
  descriptor.value = function (...args: any[]) {
    // Log method call
    console.log(
      `Calling ${propertyKey} with arguments ${JSON.stringify(args)}`
    );

    let result;

    switch (propertyKey) {
      case "add":
        result = args[0] + args[1];
        break;
      case "subtract":
        result = args[0] - args[1];
        break;
    }
    console.log("Result...=" + result);

    return result;
  };
  return descriptor;
}

class Calculator {
  @calculate
  public add(a: number, b: number) {
  }

  @calculate
  public subtract(a: number, b: number) {
  }
}

const calculator = new Calculator();
calculator.add(2, 3); 
console.log(calculator.subtract(5, 2)); 
```

## Example
Another variation
```js
function log(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
  const originalMethod = descriptor.value;
  descriptor.value = function (...args: any[]) {
    console.log(
      `Calling ${propertyKey} with arguments ${JSON.stringify(args)}`
    );

    //Call the original method implementation
    const result = originalMethod.apply(this, args);

    // Log method result
    console.log(`Result of ${propertyKey}: ${JSON.stringify(result)}`);

    return result;
  };
  return descriptor;
}

class Calculator {
  @log
  public add(a: number, b: number) {
    const result = a + b;
    console.log(`${a} + ${b} = ${result}`);
    return result;
  }

  @log
  public subtract(a: number, b: number) {
    const result = a - b;
    console.log(`${a} - ${b} = ${result}`);
    return result;
  }
}


const calculator = new Calculator();
calculator.add(2, 3); // should log "Calling add with arguments [2,3]" and "Result of add: 5"
console.log(calculator.subtract(5, 2)); // should log "Calling subtract with arguments [5,2]" and "Result of subtract: 3"
```
