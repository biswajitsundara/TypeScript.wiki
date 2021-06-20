## Any Data Type
Typescript has static type checking however sometimes we don't know the data type of the variable, usually when these are user entered values are coming from third party libraries. So we can use `Any` data type and it will accept all the type of values. We can specify the method return type as `Any` also

<pre>
let random: any;
random = 1;
console.log(random);

random = "Biswajit";
console.log(random);
</pre>

## Unknown Data Type
Unknown data type is similar to any data type however the difference is for any data type it will display intellisence of all different methods to access properties, values however unknown types are not assignable without type assertion (means convert to a specific data type)

<pre>
let notsure: unknown;
notsure = 506;
console.log(notsure);

notsure = 'Hello I am Don'
let message: unknown = (notsure as string).toUpperCase();
console.log(message);
</pre>

## Tuple
Tuple is a special data type that is used for heterogeneous collection of values. Imagine this as a row in a table having different fields with different data types. The benefit is we can pass this tuple as a function parameter also.
<pre>
let person:[string,number] = ['Bis',22];
console.log(person);
</pre>

## Multi Type
<pre>
let multiType: number | boolean;
multiType = 123;
console.log(multiType);

multiType = true;
console.log(multiType);

//multiType= '123' -- Error
</pre>

## Enums
Enums allow us to declare a set of constants and the values can be numeric or string.

<pre>
enum Color {
    Red = 'RED',
    Green = 'GREEN',
    Blue = 'BLUE'
 };

console.log(Color.Red);  //This will print RED
</pre>

If we don't specify the value, then it will behave like an array, we can access the value using the index etc.

<pre>
enum Gender {
    Male,
    Female
 };

let gen:Gender = Gender.Male;
let genString:string = Gender[1];

console.log(gen);  //This will print 0, the index
console.log(genString); //This will print Female
</pre>