Typescript has generics that allows us to parameterize `types`
* This helps us to build reusable code components that work with different types instead of a single type
* This shouldn't be mistaken for the `any` type

## The problem
Lets say we have one reusable method and it returns what we send. Then we can use the `any` data type here.
<pre>
export const display = (parm:any) : any => {
    return parm;
}

console.log(display(5));
console.log(display('biswa'));

//This is the problem with any type
//Even though we are passing number and returning number
//we can assign to a string or any other data type
const a:string = display(5);
console.log(a);

------------- OUTPUT ---------------
5
biswa
5
</pre>

## Solution
<pre>
export const disp = <Type>(arg: Type): Type =>{
    return arg;
}

const a1: number = disp(5);
// const a2:string = disp(5);     //Compile error, number is not assignable to string
console.log(a1);
------------- OUTPUT ---------------
5
</pre>
After using the generics, it understands that number is getting passed and number is being returned. So it complains that it can not be assigned to a string. Basically now it recognizes the type as number and that's where it solves the problem.