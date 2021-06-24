Function overloading means when multiple functions have the same name but they have different parameters

## The catch
* There's a difference in how it works in Java and Type Script
* In Java we can have multiple methods and multiple method implementations
* However in Typescript that's not allowed, it shows compile time error that duplicate functions are there
* The error highlights in VS code as soon as we type.
<pre>
function add(a,b):void{
    return a+b;
}

function add(a:number,b:number,c:number):number{         //compile error: duplicate function implementation
   return a+b+c;
}
</pre>

## The Rule
* We can have any number of functions with different signature
* But there should be only one function implementation.

## Example - 1
<pre>
function add(a:string, b:string):string;

function add(a:number, b:number): number;

function add(a: any, b:any): any {
    return a + b;
}

console.log(2,3);
console.log("Bis","Sund");
</pre>

## Example - 2
<pre>
function add(a: number, b: number, c: number): number;
function add(a: number, b: number): any;
function add(a: string, b: string): any;

function add(a: any, b: any, c?: any): any {
  if (c) {
    return a + b+ c;
  }
  else
     return a+b;
}

console.log(add(2,3,5));
console.log(add(2,3));
console.log(add("Bis","Sun"));
</pre>