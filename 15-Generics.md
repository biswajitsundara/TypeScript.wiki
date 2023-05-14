Typescript has generics that allows us to parameterize `types`
* This helps us to build reusable code components that work with different types instead of a single type
* This shouldn't be mistaken for the `any` type

## 1. The problem
Lets say we have one reusable method and it returns what we send. 
* Then we can use the `any` data type here.
* This is the problem with any type
* Even though we are passing number and returning number
* we can assign to a string or any other data type
```js
export const display = (parm:any) : any => {
    return parm;
}

console.log(display(5));
console.log(display('biswa'));
const a:string = display(5);
console.log(a);

------------- OUTPUT ---------------
5
biswa
5
```

## 2. Solution
* After using the generics, it understands that number is getting passed and number is being returned. 
* So it complains that it can not be assigned to a string. 
* Basically now it recognizes the type as number and that's where it solves the problem.
```js
export const disp = <Type>(arg: Type): Type =>{
    return arg;
}

const a1: number = disp(5);
// const a2:string = disp(5);     //Compile error, number is not assignable to string
console.log(a1);
------------- OUTPUT ---------------
5
```

## 3. Generic Types
We can create a generic template and create objects using the same.
```js
type myData<Type>={
  data: Type
}

type stringData = myData<string>;
type numberData = myData<number>;

const empName:stringData = {
  data: 'hello'
}

const age: numberData = {
  data: 123
}

export function app(){
  console.log(empName, age);
}
```
The same is equivalent to 
```js
type stringData = {
  data: string
}
const numberData = {
  data: 123
}
```
## 4. Generic Interface
```js
interface myData<K, V> {
  key: K;
  value: V;
}

const student: myData<number, string> = {
  key: 1,
  value: 'one',
};

const employee: myData<string, boolean> = {
  key: 'enabled',
  value: true,
};

export function app(){
  console.log(student, employee);
}
```
## 5. Generic Function
```js
const fetchData = <T>(url: string): Promise<T> => {
  return fetch(`https://jsonplaceholder.typicode.com${url}`)
    .then((response) => response.json())
    .then((data) => data as T);
};

// Usage
export function app(){
  fetchData<{ userId: number; id: number, title: string, body: string }>("/posts")
  .then((res) => {
    console.log(res);
    // res: { userId: number; id: number, title: string, body: string }
  })
  .catch((error) => {
    console.error(error);
  });
}
```
## 6. Generics with built-in functions
* We can use generics with built in functions like Set, Map
* If we don't specify the type for these then it will accept any value.
```js
const numberSet = new Set<number>();
numberSet.add(1);
//numberSet.add("Hello");  not allowed

const personMap = new Map<string, number>();
personMap.set("Mark", 12);
personMap.set("Bob", 22);
//personMap.set(23,"Bob"); not allowed

console.log(personMap);
```

## Generic Classes
Let's say we have two systems for employees where one system is having name, id as string and another system is having name as string but id is number.
We can definitely create two different classes but that's not the optimized solution. We can use generics and use it for different data types.

<pre>
class EmployeeInfo&lt;Type1,Type2&gt;{

    private name: Type1;
    private id: Type2;

    constructor(name:Type1, id:Type2){
        this.name = name;
        this.id = id;
    }
    details(name:Type1, id:Type2): void{
        this.name = name;
        this.id= id;
    }

    display(){
        console.log(this.name + ' ' + this.id);
    }
}

export const empinfo = () =&gt;{
    const hrdb = new EmployeeInfo&lt;string,string&gt;('defname','defid');
    hrdb.details('Biswajit','53453');
    hrdb.display();

    const facdb = new EmployeeInfo&lt;string,number&gt;('defname',11111);
    //facdb.details('Biswajit','53453');   //compile error
    facdb.details('Biswajit',53453);
    facdb.display();
}

empinfo();
</pre>

## Extend Generics
<pre>
class Person{
    fname: string;

    constructor(fname:string){
        this.fname = fname;
       
    }
}

class Manager extends Person{

}

class Admin extends Person{

}

class HR {

}

const disp = &lt;Type&gt;(person : Type) : Type=&gt;{
    return person;
}


export const check = () =&gt;{
    let man = new Manager('Amit');
    let admin = new Admin('Bis');
    let hr = new HR();
    
    const foo = disp(man)
    console.log(foo.fname);
    
    const foo1 = disp(admin);
    console.log(foo1.fname);

    const ab = disp(HR);   
    console.log(hr);
}

</pre>

Now lets say we want to restrict the `disp()` method to accept only classes those extend `Person` class. Which means it won't accept the `disp(hr)` as the Hr class doesn't extend the Person class.

<pre>
const disp = &lt;Type extends Person&gt;(person : Type) : Type=>{
    return person;
}

 //const ab = disp(HR);   //compile error
 console.log(hr);
</pre>

