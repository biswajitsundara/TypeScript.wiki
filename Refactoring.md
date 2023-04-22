## Avoid Nested IF ELSE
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
