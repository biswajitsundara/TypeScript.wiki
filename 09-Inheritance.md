Inheritance means one class inherits the properties of another class
* The class that extends another class is called child class / derived class
* The class that gets extended is called base class / parent class
* `extends` keyword is used to establish the relation

## Base Class
<pre>
export class Father {

    public name:string;
    private adhaar:number;
    protected bankBalance:number;

    constructor(name:string){
       this.name=name;
       this.adhaar = 534534;
       this.bankBalance = 50000;
       console.log(`${this.name}'s father is called`);
    }

    getAdhaar(){
        console.log(`The adhaar number = ${this.adhaar}`);
    } 
}
</pre>

## Child class
<pre>
export class Son extends Father {

    private age:number;
    
    constructor(name:string){
        super(name);
    }

    public getBankBalance(){
        console.log(this.bankBalance);
    }
}

const roy = new Son("Mark Roy");
console.log(roy.name);
roy.getBankBalance();
roy.getAdhaar();
</pre>

## Observation
* The `name` property is accessible outside of the class also as that's public. 
* The `Aadhar` is not accessible by the child class as its private
* The `bankBalance` is protected so can only be accessible by the child class, not outside of the child class.