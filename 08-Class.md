* TypeScript supports object-oriented programming features like classes, interfaces, etc. 
* A class in terms of OOP is a blueprint for creating objects.
* Class members are `public` by default and public members can be accessed every where
* `private` members can only be accessed within the same class functions/constructor not outside of the class
* `protected` members are similar to private only but one exception is it can be accessed by the deriving class

<pre>
export class Employee{

    private name:string;
    public age:number;
    protected phone:string;

    constructor(name:string){
        this.name=name;
    }

    greet(){
        console.log(`Hello, My name is ${this.name}`);
    }
}

let emp = new Employee('biswajit');
emp.greet();
</pre>