## The problem
When the `withdraw()` function is called. It will start executing other functions without waiting for the `enterPin()` function to complete. However the processing should happen in sequence.
<pre>
const enterPin = () =>{
    setTimeout(()=>{
        console.log('entered the pin = 123');
    },5000);
    
}

const enterAmount = () =>{

    setTimeout(()=>{
        console.log('entered the amount = 3000');
    },3000);
}

const dispenseCash = () =>{

    setTimeout(()=>{
        console.log('Please collect the cash..');
    },2000);
   
}

export const withdraw = () =>{
    enterPin();
    enterAmount();
    dispenseCash();
}


----------- OUTPUT --------------
Please collect the cash..
entered the amount = 3000
entered the pin = 123
</pre>

## Solution
<pre>
//This is the solution code to demonstrate we can achieve synchronization using promises

const enterPin = async () => {

    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve("one");
            console.log('entered the pin = 123');
        }, 5000);
    })
}

const enterAmount = async () => {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve("two");
            console.log('entered the amount = 3000');
        }, 3000);
    });
}

const dispenseCash = async () => {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve("three");
            console.log('Please collect the cash..');
        }, 2000);
    });
}

export const withdrawHdfc = async () =>{
    await enterPin();
    await enterAmount();
    await dispenseCash();
}
</pre>