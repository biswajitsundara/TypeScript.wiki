* As we know typescript is known for static typing so data types are important
* Some common data types are number , string , boolean etc
* Data type to represent collections we have enum, tuple, Array
* Some special data types are - void , null , undefined , any

## Basic Data Types
This way we can specify the data type of variables and use it in type script. Please note export{} is used to avoid the error let is block scoped.
In this example age is number so if we assign string it will throw compile time error.
<pre>
export{}
let name:string = "Biswajit Sundara";
let age:number = 21;
let isMarried:boolean = false;

console.log(name);
console.log(age);
console.log(isMarried);
</pre>

## Null & Undefined
null and undefined are also data types and can be assigned as values
<pre>
let n: null = null;
let u: undefined = undefined;
console.log(n);
console.log(u);

let n1: boolean = null;
let u1: string = undefined;

console.log(n1);
console.log(u1);
</pre> 

## Variables
* Before ES6, Java Script variables had only two scopes `Global` and `Function`
* The ES6 introduced two new keyswords `let` and `const` 
* These key words provide block scope in Java Script

## Re declaring variables
We know using `let` we can not re declare the variables. However the problem is if we do so in Java Script there won't be any error until we run the code however if we try to do the same in type script, in the IDE itself it will highlight the errors.

<pre>
//allowed in java script but not in typescript

let a=5;
let a="Biswa";
console.log(a);
</pre>
 
## Re assigning values
We can't change the value if its declared as `const` however if we use `let` then to the same variable we can assign values of different data types in Java Script however that's not allowed in Type Script
<pre>
let a=5;
a="Biswa";
console.log(a);
</pre>


## Template Literals
We can insert the variables inside a string and that's called expression or template literals. This should be enclosed by back ticks `(``)`
<pre>
export{}
let name:string = "Biswajit Sundara";
let age:number = 21;
const intro:string = `My name is ${name} & I am ${age} years old`;

console.log(intro);
</pre>
This will print - My name is Biswajit Sundara & I am 21 years old

