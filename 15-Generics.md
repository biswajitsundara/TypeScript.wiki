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

------------- OUTPUT ---------------
5
biswa
</pre>