Functions are a set of statements to perform specific task and this helps in achieving code reusability.

## The Javascript approach
The problem with this approach is the add function accepts any data type
<pre>
function add(a, b){
    return a+b;
}

console.log(add(2,3));   //print 5
console.log(add(2,'Bis'));   //print 2Bis
</pre>

## The Typescript approach
We will mention the data type of the function parameters
<pre>
function mult(num1: number, num2:number){
    return num1*num2;
}

console.log(mult(2,3));
//console.log(mult(3,'hello'));   //compilation error
</pre>

## Function with Return type
We can specify the return type of the function. If it doesn't return anything then we can keep it blank or void. Also lets switch to the arrow functions as the function keyword is outdated.
<pre>
const empname = (fname: string, lname:string):string =>{
    return fname.concat(lname)
}
console.log(empname("Bis","Sund"));
</pre>

## Function with valid arguments
If we want to develop a function that will accept only valid arguments.  

<pre>
export const verifyStatus = (status: 'OPEN' | 'CLOSED') => {
    console.log('Status is ' + status);
}
verifyStatus('OPEN');
verifyStatus('CLOSED');
verifyStatus('REOPEN'); //This will throw compile time error
</pre>

## Function with Optional arguments
If we want to keep some arguments optional so that while invoking the method it will work with or without providing the argument then we need to use `(?:)` before the data type. Please note the optional argument should be the last argument in the method, we can't keep required parameter after optional parameter. There can be any number of optional parameters and the value will be undefined if its not supplied.

<pre>
export const getUserName = (firstName: string, lastName: string, middleName?: string) => {
    let name;
    if (middleName) {
        name = firstName.concat(middleName).concat(lastName);
    }
    else {
        name = firstName.concat(lastName);
    }
    console.log(name);
}
getUserName("Biswajit", "Sundara");
getUserName("Biswajit", "Sundara", "Kumar");
</pre>

## Function with Default Argument
Let's say we have a function applyDiscount() and we have some default discount to apply. So we can assign that default amount in the method argument itself so that during run time if we are not specifying the value for that argument, it will take the default argument else the value that's passed to it.
<pre>
export const applyDiscount = (billAmount:number, discount:number=0.05) =>{
      let deductible:number = billAmount*discount;
      console.log(deductible);
}
applyDiscount(5000);
applyDiscount(5000, 0.2);
</pre>