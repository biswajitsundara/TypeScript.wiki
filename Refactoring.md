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