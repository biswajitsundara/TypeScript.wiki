Function overriding is the concept where child class can override a function of a parent class.

* The function name should be same in `parent` and `child` class
* The number of parameters and the names, data type should exactly match as of parent class.
* Overriding happens only in the inheritance relationship
* The child class function is invoked.

## Parent class
<pre>
export class RBI {

    constructor(){
        console.log('RBI is called..');
    }

    getInterestRate(){
        console.log('InterestRate = 2%');
    }
}
</pre>

## Child class
<pre>
import { RBI } from "./rbi";

export class SBI extends RBI {
    
        constructor(){
        super();
        console.log('SBI bank is called');
    }

    getInterestRate(){
        console.log('Interest rate = 4.7%');
    }
}
</pre>

## App
<pre>
import { SBI } from "./sbi";

let sbi = new SBI();
sbi.getInterestRate();
</pre>