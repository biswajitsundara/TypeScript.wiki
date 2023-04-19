## The problem

```ts
const fetchDataFromAPI = () => {
  setTimeout(() => {
    return "data";
  }, 2000);
};

const displayData = (item: any) => {
  setTimeout(() => {
    console.log(`processing ${item}`);
  }, 1000);
};

const app = () => {
  const data = fetchDataFromAPI();
  displayData(data);
};

app();
```
This will print `processing undefined` because it did not wait until the `fetchDataFromAPI()` is completed.

## The Solution
```ts
const fetchDataFromAPI = async (): Promise<string> => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      console.log("fetching..");
      resolve("data");
    }, 2000);
  });
};

const displayData = async (item: any): Promise<boolean> => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      console.log(`processing ${item}`);
      resolve(true);
    }, 1000);
  });
};

const app = async () => {
  const item = await fetchDataFromAPI();
  await displayData(item);
};

app();
```

This will print the below in the correct sequence
```console
fetching..
processing data
```