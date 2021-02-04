# Type Script
Type Script is an open source programming language developed by Microsoft.
* It's a super set of Java Script, means it has all the features of Java Script plus additional features
* Type Script is object oriented. Means we have class, interface, Object concepts here.
* Type Script highlights errors at compile time where as Java Script throws error at run time. This is one advantage.
* We can use type script anywhere where we use Java Script (web development, automation script etc)
* We can not run type script, we need to first compile the code and convert it to java script file, and run the .js file.

## 1. Install Node.Js
* Search "node download" in google or go to <a href="https://nodejs.org/en/download/">https://nodejs.org/en/download/</a>
* For windows download the installer (.msi) as per the system 32 or 64 bit.
* Once installed go to program files/node js folder and copy the path `C:\Program Files\nodejs`
* Create a new environment variable under system variables `NODE_HOME` with the above path
* Append the path in `Path` variable also.
* Then open command prompt and type this command `node -v`
* If it returns the version number like `v12.18.2` then node js is successfully installed.

## 2. Check npm is available
* npm stands for node package manager. It's included in the Node.Js  
* Open command prompt and type this command `npm -v`
* If it returns the version number like `6.14.5` then node js is successfully installed.

## 3. Install Visual Studio Code IDE
* We can use IDE like Eclipse, WebStorm however Visual Studio Code is the best IDE for TypeScript
* This can be downloaded from here - <a href="https://code.visualstudio.com/docs?dv=win">https://code.visualstudio.com/docs?dv=win</a>
* Visual studio has licensing cost but the community version is free.


## 4. Install Type Script
* Type Script is the super set of Java Script. Means It has all the features from Java Script and more.
* Open command prompt and type `npm install -g typescript` to install type script
* Use the command `tsc helloworld.ts` to compile/generate the java script file out of type script.


## 5. Check Type Script is installed
Enter the command `tsc -v` to check if type script is installed globally.

## 6. How to execute Type Script files
* First compile the file using the command `tsc hello-world.ts`
* Then run the java script file that's generated from the above command `node hello-world.js`


## Reference
<a href="https://www.typescriptlang.org/"> https://www.typescriptlang.org/</a>