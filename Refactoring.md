## 1. Avoid Nested IF ELSE
There are two ways one is `switch case` another is using object lookup.

```js
function processInput(input: string) {
  const lookup = {
    'A': 'Option A selected',
    'B': 'Option B selected',
    'C': 'Option C selected'
  };
  return lookup[input] || 'Invalid option';
}
```
**Before Refactoring**
```js
function calculateDiscount(price: number, category: string, customerType: string) {
  let discount = 0;
  
  if (category === 'electronics') {
    if (customerType === 'premium') {
      discount = 0.1 * price;
    } else if (customerType === 'regular') {
      discount = 0.05 * price;
    }
  } else if (category === 'furniture') {
    if (customerType === 'premium') {
      discount = 0.15 * price;
    } else if (customerType === 'regular') {
      discount = 0.1 * price;
    }
  } else if (category === 'clothing') {
    if (customerType === 'premium') {
      discount = 0.2 * price;
    } else if (customerType === 'regular') {
      discount = 0.15 * price;
    }
  }
  
  return discount;
}
```
**Refactored example**
```js
type CustomerType = "premium" | "regular";

interface Discounts {
  electronics: {
    premium: number;
    regular: number;
  };
  furniture: {
    premium: number;
    regular: number;
  };
  clothing: {
    premium: number;
    regular: number;
  };
}

const discounts: Discounts = {
  electronics: { premium: 0.1, regular: 0.05 },
  furniture: { premium: 0.2, regular: 0.1 },
  clothing: { premium: 0.15, regular: 0.1 },
};

export function calculateDiscount(price: number,category: keyof Discounts, customerType: CustomerType) {
  const categoryDiscounts = discounts[category];
  const customerDiscount = categoryDiscounts[customerType]; // no error
  return price * customerDiscount;
}

const discount = calculateDiscount(100, 'electronics', 'premium'); 
console.log(discount); // returns 10();
```

## 2. Refactoring Loops
Replace the for/while loops with array methods.
```js
const numbers = [1, 2, 3, 4, 5];

numbers.forEach((num) => {
  console.log(num);
});
```

```js
const numbers = [1, 2, 3, 4, 5];

const doubledNumbers = numbers.map((num) => {
  return num * 2;
});

console.log(doubledNumbers);
```

```js
const numbers = [1, 2, 3, 4, 5];

const evenNumbers = numbers.filter((num) => {
  return num % 2 === 0;
});

console.log(evenNumbers);
```
```js
const numbers = [1, 2, 3, 4, 5];

for (const num of numbers) {
  console.log(num);
}
```
### 3. Refactoring Nested Loops
Try to nest the array methods.

```js
const matrix = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9],
];

const mappedMatrix = matrix.map((row) => {
  return row.map((cell) => cell * 2);
});

console.log(mappedMatrix);
// Output: [[2, 4, 6], [8, 10, 12], [14, 16, 18]]
```

Realworld Example
```js
interface Product {
  name: string;
  price: number;
  reviews: number[];
}

const products: Product[] = [
  {
    name: 'Product A',
    price: 10,
    reviews: [4, 5, 3, 4, 5],
  },
  {
    name: 'Product B',
    price: 20,
    reviews: [2, 3, 4, 2, 3],
  },
  {
    name: 'Product C',
    price: 30,
    reviews: [5, 5, 5, 4, 5],
  },
];

const productRatings = products.map(product => {
  const { name, reviews } = product;
  const averageRating = reviews.reduce((acc, rating) => acc + rating, 0) / reviews.length;
  return { name, averageRating };
});


export function app(){
  console.log(productRatings);
}

app();

```

## 4. Destructuring
Destructuring assignment allows us to extract values from an object or an array 
* and assign them to variables with the same name as the object's properties or array's elements.

```js
const person = {
  name: "Alice",
  age: 30,
  address: {
    street: "123 Main St",
    city: "Anytown",
    state: "CA"
  }
}

export function app(){
  const { name, age } = person;
  console.log(name,age);
}
```
We can also use destructuring to extract properties from nested objects
```js
const { address: { city } } = person;
console.log(city);
```

Destructuring can also be used with arrays.
```js
const numbers = [1, 2, 3, 4, 5];
const [first, second, ...rest] = numbers;
console.log(first); //prints 1
console.log(rest); //prints [3,4,5]
```