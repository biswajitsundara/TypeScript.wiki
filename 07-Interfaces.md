Interface is a contract that every entity must adhere to.
* we can make properties optional in interfaces also E.g `lastName?:string`
* Then if we create object without having the last name field also it will work.
* An interface can extend another interface
* An interface can extend to a class, only the function signatures will be inherited not the implementation.

## Without Interface
We will have to mention each and every property name in the function parameter. It becomes difficult to maintain when we have more number of properties (parameters to be mentioned in the function)

<pre>
function fullName(person : {firstName:string, lastName:string}){
    console.log(`My name is ${person.firstName} ${person.lastName}`);
}

let name ={
    firstName : 'Biswajit',
    lastName : 'Sundara'
}
fullName(name);
</pre>

## With Interface
The solution is we will create an interface and then pass the variable of interface type in the function. Also I have used ES6 arrow function in this example.
<pre>
interface Person{
    firstName: string;
    lastName: string;
}

const personName = (person:Person) => {
    console.log(`My name is ${person.firstName} ${person.lastName}`);
}

let pname = {
    firstName : 'Priyanka',
    lastName : 'Chopra'
}
personName(pname);
</pre>

## Class Implementing Interface
We can make the interface properties readonly E.g `readonly firstName` private/public access specifiers are not allowed.
<pre>
interface Employee{
    firstName: string;
    lastName: string;
}

class GenPerson implements Employee{
    firstName: string;
    lastName: string;
    private name;
 
    constructor(firstName:string,lastName:string){
        this.name = firstName.concat(lastName);
    }

    display(){
        console.log(`My name is ${this.name}`);
    }
    
}

const prsn = new GenPerson("Mark","Roy");
prsn.display();
</pre>
