## Methods with valid arguments
If we want to develop a method that will accept only valid arguments.  

<pre>
export const verifyStatus = (status: 'OPEN' | 'CLOSED') => {
    console.log('Status is ' + status);
}
verifyStatus('OPEN');
verifyStatus('CLOSED');
verifyStatus('REOPEN'); //This will throw compile time error
</pre>

## Methods with Optional arguments
If we want to keep some arguments optional so that while invoking the method it will work with or without providing the argument then we need to use `(?:)` before the data type. Please note the optional argument should be the last argument in the method, we can't keep required parameter after optional parameter.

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

## Methods with Default Argument
Let's say we have a method applyDiscount() and we have some default discount to apply. So we can assign that default amount in the method argument itself so that during run time if we are not specifying the value for that argument, it will take the default argument else the value that's passed to it.
<pre>
export const applyDiscount = (billAmount:number, discount:number=0.05) =>{
      let deductible:number = billAmount*discount;
      console.log(deductible);
}
applyDiscount(5000);
applyDiscount(5000, 0.2);
</pre>