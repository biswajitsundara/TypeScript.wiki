Typescript is the language and we can create a `node` project to leverage the `Node js` features

## Create a Node Project
* Create an empty folder e.g `tsproject`
* Go to VS Code -> Open the folder
* Open terminal
* Type `npm init`
* It will ask basic inputs like package name, author, etc
* Enter details, press enter to skip any question
* at last it will ask to confirm -> type `yes`
* Finally we will see a file `package.json` is created under the project

## Package.json
The created package.json file is below.
<pre>
{
  "name": "tsproject",
  "version": "1.0.0",
  "description": "type script project",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Biswajit Sundara",
  "license": "ISC"
}
</pre>

## Components of Package.json
* <b>Main</b> - The file name at the `main` key is at the entry point. That means if we run the project it will run the `index.js` Since this is typescript project, we need to have index.ts and then it will be converted to index.js

* <b>Scripts</b>  - We can configure the commands in this section. For example we can configure the `start` and by running only the start command we can execute a big command 

## Configure Commands
We know that we can not run type script files and we will have to compile and then run the java script files. So lets configure these commands.

<pre>
"scripts": {
    "start": "tsc && node src/out/index.js"
},
</pre>

Now every time just type `npm start` and it will compile the entire project, convert all the type script files to java script files and then run the `index.js` file