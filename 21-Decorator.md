A decorator is a special kind of declaration that can be attached to a class declaration, method, accessor, property, or parameter. 
* Decorators use the @ symbol followed by the decorator name to annotate or modify the behavior of the target declaration.
* A decorator is a function that can take one, two, or three parameters depending on where it is applied. 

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
