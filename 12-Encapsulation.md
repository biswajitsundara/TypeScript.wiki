Encapsulation is the idea of bundling data and methods together as single unit. 

<pre>
class Person {

    private name:string;
    private age:number;

    getname(){
       return this.name;
    }

    getage(){
        return this.age;
    }

    setname(name:string){
        this.name = name;
    }

    setage(age:number){
        this.age = age;
    }
}

let prsn = new Person();
prsn.setname('Biswajit');
prsn.setage(21);

console.log(`I am ${prsn.getname()} & ${prsn.getage()} years old`);
</pre>