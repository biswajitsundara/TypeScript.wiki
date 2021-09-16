When the number of parameters that a function will receive is not known or can vary, we can use rest parameters.
* We can pass zero or more arguments to the rest parameter.
* The compiler will create an array of arguments with the rest parameter name provided by us.
* Rest parameters must come last in the function definition, else compiler will show an error. 

### Example 1
<pre>
export const display = (...names: string[]) =>{
    names.forEach((name)=>{
       console.log(name);
    })
}

display('Amit','Amir');
display('Hri','Sahrukh','Kajol');
</pre>

### Example 2
<pre>
export const Greet = (greeting: string, ...names: string[]) => {
    return greeting + " " + names.join(", ");
}

const x = Greet('Hello','John', 'Jack');
console.log(x);

const y =Greet('Hello');
console.log(y);
</pre>
