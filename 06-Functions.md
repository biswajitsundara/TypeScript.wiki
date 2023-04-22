Functions are a set of statements to perform specific task and this helps in achieving code reusability.

## 1. The Javascript approach
The problem with this approach is the add function accepts any data type
```js
function add(a, b){
    return a+b;
}

console.log(add(2,3));   //print 5
console.log(add(2,'Bis'));   //print 2Bis
```

## 2. The Typescript approach
We will mention the data type of the function parameters
```js
function mult(num1: number, num2:number){
    return num1*num2;
}

console.log(mult(2,3));
//console.log(mult(3,'hello'));   //compilation error
```

## 3. Function with Return type
We can specify the return type of the function. If it doesn't return anything then we can keep it blank or void. Also lets switch to the arrow functions as the function keyword is outdated.
```js
const empname = (fname: string, lname:string):string =>{
    return fname.concat(lname)
}
console.log(empname("Bis","Sund"));
```

## 4. Function with valid arguments
If we want to develop a function that will accept only valid arguments.  

```js
export const verifyStatus = (status: 'OPEN' | 'CLOSED') => {
    console.log('Status is ' + status);
}
verifyStatus('OPEN');
verifyStatus('CLOSED');
verifyStatus('REOPEN'); //This will throw compile time error
```

## 5. Function with Optional arguments
If we want to keep some arguments optional so that while invoking the method it will work with or without providing the argument then we need to use `(?:)` before the data type. Please note the optional argument should be the last argument in the method, we can't keep required parameter after optional parameter. There can be any number of optional parameters and the value will be undefined if its not supplied.

```js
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
```

## 6. Function with Default Argument
Let's say we have a function applyDiscount() and we have some default discount to apply. So we can assign that default amount in the method argument itself so that during run time if we are not specifying the value for that argument, it will take the default argument else the value that's passed to it.
```js
export const applyDiscount = (billAmount:number, discount:number=0.05) =>{
      let deductible:number = billAmount*discount;
      console.log(deductible);
}
applyDiscount(5000);
applyDiscount(5000, 0.2);
```

## 7. Fetching function Name
Using the `name` attribute we can get the function name.
```js
function myFunction(){
  console.log(`function name ${myFunction.name}`);
}
myFunction();
```
This works for arrow functions also
```js
const myFunction = () =>{
  console.log(`function name ${myFunction.name}`);
}
```
Sometimes we assign anonymous function to a variable, it won't have a name.