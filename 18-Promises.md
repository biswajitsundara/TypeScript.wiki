## The problem
When the `withdraw()` function is called. It will start executing other functions without waiting for the `enterPin()` function to complete. However the processing should happen in sequence.
<pre>
export const enterPin = () =>{
    setTimeout(()=>{
        console.log('entered the pin = 123');
    },2000); 
}

export const enterAmount = () =>{
    console.log('entered the amount = 3000');
}

export const dispenseCash = () =>{
    console.log('Please collect the cash..');
}

export const withdraw = () =>{
    enterPin();
    enterAmount();
    dispenseCash();
}

----------- OUTPUT --------------
entered the amount = 3000
Please collect the cash..
entered the pin = 123
</pre>

## Solution
<pre>
const enterPin = () =>{
    return new Promise((resolve, reject)=>{
        setTimeout(()=>{
            resolve(true);
            console.log('entered the pin = 123');
        },2000);
    }) 
}

const enterAmount = () =>{

    return new Promise((resolve, reject)=>{
        setTimeout(()=>{
            resolve(true);
            console.log('entered the amount = 3000');
        },3000);
    }) 
}

const dispenseCash = () =>{

    return new Promise((resolve, reject)=>{
        setTimeout(()=>{
            resolve(true);
            console.log('Please collect the cash..');
        },3000);
    }) 
    
}

export const atmwithdraw = () =>{
    enterPin();
    enterAmount();
    dispenseCash();
}
</pre>