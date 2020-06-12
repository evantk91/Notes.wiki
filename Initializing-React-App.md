## Introduction
* node module **create-react-app** generates a boiler plate version of a React application
* provides consistent struct for React apps, out of the box build script and development server
* install create-react-app globally using **npm install -g create-react-app**

  ```
  create-react-app <name-of-app>
  ```
* **npm start** - starts the development server
## React app structure
* create-react-app sets up the main structure of the application as well as a couple of developer settings
* **.gitignore** - standard file used by the source control tool git to determine which files and directories to ignore when committing the code
* **package.json** - outlines all the settings for the React app
   * name - name of your app
   * version - current version
   * "private": true - failsafe setting to avoid accidently publishing your app as a public package within the npm ecosystem
* **node_modules** - contains dependencies and sub-dependencies of packages used by the current React app
* **package-lock.json** - contains the exact dependency tree installed in **node_modules**
* **public** - directory contains assets that will be served directly without additional processing
* **src** - contains javaScript that will be processed by webpack and serves as the heart of the app
