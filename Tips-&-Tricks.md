## Satisfies

In the below example lets say we want to print the upper case of color value
* when we do `shape.color.` then it will not display string methods.
```js
export type Shape = {
   type: "oval" | "rect";
   color: string | number;
};

const shape: Shape = {
  type: "rect",
  color: "red"
};

export function app(){
  console.log(shape.color.);
}
```
Let's fix this using satisfies 
```js
export type Shape = {
   type: "oval" | "rect";
   color: string | number;
};

const shape = {
  type: "rect",
  color: "red"
} satisfies Shape;

export function app(){
  console.log(shape.color.toUpperCase());
}
```