Lets find out answers for the below
* How can we return a promise of void?
* Do we need await if we are not returning a value?

## The Problem
```ts
async function checkAuthentication(credentials: string): Promise<void> {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (credentials) {
        console.log("Authenticating user..");
        resolve();
      } else {
        reject(new Error("User is not authenticated."));
      }
    }, 2000);
  });
}

async function Login() {
  console.log("Logged in to application");
}

async function main(): Promise<void> {
  return new Promise(async (resolve, reject) => {
    checkAuthentication("user");
    Login();
    resolve();
  });
}

async function app() {
  await main();
}

app();
```
This will print the below, means the behaviour is asynchronous
```console
Logged in to application
Authenticating user..
```

## The solution
```ts
async function checkAuthentication(credentials: string): Promise<void> {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (credentials) {
        console.log("Authenticating user..");
        resolve();
      } else {
        reject(new Error("User is not authenticated."));
      }
    }, 2000);
  });
}

async function Login() {
  console.log("Logged in to application");
}

async function main(): Promise<void> {
  return new Promise(async (resolve, reject) => {
    await checkAuthentication("user");
    await Login();
    resolve();
  });
}

export async function app() {
  await main();
}
```
This will print the below, means synchronous behaviour
```console
Authenticating user..
Logged in to application
```

## Observation
* We need to use `await` even though we are extracting the value or not
* If the parent function is returning a promise that doesn't ensure it will wait until the promise is resolved for child functions
* We will have to add `await` to child functions if we want to execute synchronous.