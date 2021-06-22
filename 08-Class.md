* TypeScript supports object-oriented programming features like classes, interfaces, etc. 
* A class in terms of OOP is a blueprint for creating objects.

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