Array is a special data type that stores multiple values sequentially. We can store different data types also but the best practice is to store similar data types.

## Declare array and assign values at the same time
<pre>
let cars:string[] = ['BMW','Maruti','Nano'];

cars.forEach((car)=>{
   console.log(car);
})
</pre>

## Declare empty array and then assign values
<pre>
let phone:number[] =[];
phone.push(123);
phone.push(456);

for(let i=0;i&lt;phone.length;i++){
    console.log(phone[i]);
}
</pre>

## Array with new Array()
This is not recommended approach to declare array.
<pre>
let married:Array<Boolean> = new Array(true,false);
let j=0;
while(j &lt; married.length){
    console.log(married[j]);
    j++;
}
</pre>

## Two dimensional array
<pre>let person:string[][]=[];
person.push(['1','2']);
person.push(['3','4']);
person.forEach((prsn)=>{
    console.log(prsn[0]);
    console.log(prsn[1]);
    console.log(prsn);
})
</pre>
## Passing array as an argument
<pre>let fruits:string[];
fruits = ['Apple','Mango','Banana'];
const display=(fruits:string[])=>{
   console.log(fruits[0]);
}
</pre>

display(fruits);

## Multi type array
<pre>let values: (string | number)[] = ['Apple', 2, 'Orange', 3, 4, 'Banana']; 
values.forEach((val)=>{
    console.log(val);
})
</pre>

## Sorting Array
<pre>
let names:string[] = ['Kabir','Biswajit','Lalan'];
names.sort();
names.forEach((name)=>{
    console.log(name);
})

names.reverse();
names.forEach((name)=>{
    console.log(name);
})
</pre>