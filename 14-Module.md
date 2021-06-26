Modules are like independent component in a large application code base.
* Module prevents the default global scope
* So all variables, classes, functions declared in a module are not accessible outside the module.
* Those can be explicitly exported using `export` keyword.


## Types of Modules
Internal modules are out dated and now days only external modules are used.
* Internal modules
* External modules


## Internal Module
Internal module is the local grouping of variable, class, interfaces etc as a single unit and can be exported to another file/module.

<br><b>Module</b>
<pre>
//Mod.ts

 module calc {   
    export function add(a, b) {    
       console.log("Sum: " +(a+b));   
    }   

    export function sub(a, b) {    
        console.log("Sub: " +(a-b));   
     }   
 }  

 calc.add(2,3);   //print 5
</pre>

If we prefix `export` with the `module` then the whole module can be accessed outside of this file.

<br><b>Namespace</b>
<pre>
//Mod.ts
 namespace tictoc {   
    export function mark(a) {    
       console.log(`Place ${a} is marked`);   
    }   
 } 
 tictoc.mark(2);      //place 2 is marked
</pre>

If we prefix `export` with the `namespace` then the whole module can be accessed outside of this file.

## External Module
Here we can treat any class, function, interface as individual component and then export it to outside. Then in other files we need to import the same.

<b>mod.ts</b>
<pre>
export const greetings = () =>{
     console.log('Hello');
 }
</pre>

<b>app.ts</b>
<pre>
import { greetings} from "./mod";

greetings();
</pre>