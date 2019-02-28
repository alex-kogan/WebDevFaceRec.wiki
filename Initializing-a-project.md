# Initializing a project

## Installing Node.js 
* Visit [Node.js](https://nodejs.org/en/) download page and get latest version
* Run via Node.js cmd or regular cmd (please note that to run a server you would need the Node.js cmd)

## Packages to install
**How to install:** `~/npm install <add parameters here> <add package name here>`
* tachyons - [A CSS Toolkit](https://tachyons.io/). BDP - Import this into the index.js file
* redux-react
* redux
* redux-logger
* redux-thunk

## Create a react app
* **~/create-react-app _name-of-your-project_** This should be done in the parent folder where you wish to have your project folder
* **Make chrome the default browser** - create a file named **.env.loacl**, place it in the root folder
  * in the file add: _BROWSER=chrome_
* Clear the non-essentials:
  * Delete logo.svg
  * Delete `import logo from './logo.svg';`
  * Delete everything inside `<div calssName='App"> `