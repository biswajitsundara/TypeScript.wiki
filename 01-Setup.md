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
* This will install type script globally and all the local projects can use it

## 5. Set Environment variable
Add this to PATH variable under user variables -> C:\Users\biswa\AppData\Roaming\npm\node_modules

## 6. Check Type Script is installed
Enter the command `tsc -v` to check if type script is installed globally.

## Notes
* Restart the visual studio code post installing the packages else it might not work
* If the `tsc` or other commands don't work from visual studio code terminal then we will have to change the execution policy
* Use the command `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`
* Refer - https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.1