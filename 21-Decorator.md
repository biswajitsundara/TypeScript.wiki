A decorator is a special kind of declaration that can be attached to a class declaration, method, accessor, property, or parameter. 
* Decorators use the @ symbol followed by the decorator name to annotate or modify the behavior of the target declaration.
* A decorator is a function that can take one, two, or three parameters depending on where it is applied. 
* Decorators can be applied on `class declaration`, `method`, `accessor`, `property`, `or parameter`.


## Example
```js
function reportableClassDecorator<T extends { new (...args: any[]): {} }>(constructor: T) {
  return class extends constructor {
    reportingURL = "http://www...";
  };
}
 
@reportableClassDecorator
class BugReport {
  type = "report";
  title: string;
 
  constructor(t: string) {
    this.title = t;
  }
}

export function app(){
  const bug = new BugReport("Needs dark mode");
  console.log(bug.title); // Prints "Needs dark mode"
  console.log(bug.type); // Prints "report"
  console.log(bug); //Prints reportingURL also but we can't say bug.reportingURL
}
```

## Example
```js
// Define a decorator function that logs the class name and its methods
function logMethods(target: any) {
  // Get the class name
  const className = target.name;

  // Get the list of property keys
  const propertyKeys = Object.getOwnPropertyNames(target.prototype);

  // Iterate over each property key
  propertyKeys.forEach((key) => {
    // Get the property descriptor for the property
    const descriptor = Object.getOwnPropertyDescriptor(target.prototype, key);

    // Check if the property is a method (i.e. a function)
    if (descriptor && typeof descriptor.value === "function") {
      // Replace the original method with a new method that logs the method name
      const originalMethod = descriptor.value;
      descriptor.value = function (...args: any[]) {
        console.log(`[${className}] ${key}(${args})`);
        return originalMethod.apply(this, args);
      };
      Object.defineProperty(target.prototype, key, descriptor);
    }
  });
}

// Apply the class decorator to a class
@logMethods
class MyClass {
  private name = "Mark";
  private age = 30;

  public getName(): void {
    console.log("my name " + this.name);
  }
  public getAge(): void {
    console.log("my age" + this.age);
  }
}

export function app() {
  // Create an instance of the decorated class
  const myObj = new MyClass();

  // Call a method on the instance
  myObj.getName();
  myObj.getAge();
}

```