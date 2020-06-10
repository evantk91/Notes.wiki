## Introduction
* addressing the gap between new JavaScript syntax and syntax that web browsers recognize
* two important tools to address browser compatibility issues:
   * **caniuse.com** - website that provides data on web browser compatibility
   * **Babel** - JavaScript library that converts new ES6 to ES5
## caniuse.com
* it is important for you to know how to look up browser support on a feature by feature basis
* in caniuse.com, you can enter a feature and see what percentage of browsers recognize it
* you can also see when each major web browser added support
## Babel
* ECMA made ES6 backwards compatible with ES5
* transpiles ES6 to ES5
* first, place ES6 JavaScript file in a directory called **src**
* use **npm** to access and manage Node packages
* run **npm init** to create a **package.json** file - the terminals prompts you to fill in fields for the project's metadata
* **package.json** file contains information:
  * metadata
  * a list of node packages required for the project
  * key-value pairs for command line scripts
* **npm install** creates a node_modules folder - copies package files and all dependencies for the given package
* install Babel with two commands:
  
  ```
  npm install babel-cli -D
  npm install babel-present-env -D
  ```
* **babel-cli** includes command line tools, **babel-preset-env** has code that maps any JavaScript feature to ES5
* -D flag instructs npm to add each package to **devDependencies** in **package.json**
* one packages are added to package.json, others can run 
* **npm install** to install all required node packages
* **.babelrc** - specifies the initial JavaScript version, the presets are set to transpile JavaScript code from versions ES6 and later

   ```
   {
      "presets": ["env"]
   }
   ```
## Babel Source Lib
* specify a script in package.json initiates the ES6+ to ES5 transpilation
* package.json property **"scripts"** holds an object for specifying command line shortcuts
* we can add a **"build"** script as follows:

  ```
  "scripts": {
     "test": "echo \"Error: no test specified\" && exit 1",
     "build": "babel src -d lib"
  }
  ```
  * **babel** - command call to transpile code
  * **src** - instructs babel to transpile all code inside the src directory
  * **-d** - instructs babel to write the transpiled code to a directory
  * **lib** - writes the transpiled code to a directory called lib 
* Now, we call the build script from the command line to transpile and write ES5 code to lib as follows:

  ```
  npm run build
  ```