# [React](https://react.dev/)
React (also known as React.js or ReactJS) is a free and open-source front-end JavaScript library for building user interfaces based on components. It is maintained by Meta (formerly Facebook) and a community of individual developers and companies. React can be used to develop single-page, mobile, or server-rendered applications with frameworks like Next.js. Because React is only concerned with the user interface and rendering components to the DOM, React applications often rely on libraries for routing and other client-side functionality.

## 0. Preparing the Development Environment.

### 0.1. Installing Node.js
Download and install Node.js from https://nodejs.org/en
#### 0.1.1. Checking the Node Version in CMD
`node -v`
#### 0.1.2. Checking NPM in CMD
`npm -v`
#### 0.1.3. Installing the create-react-app Package(Optional)
`npm install --global create-react-app`
### 0.2. Installing Git
Download and install from https://git-scm.com/downloads
#### 0.2.1. Installing Git on Linux
`sudo apt-get install git`
#### 0.2.2. Checking Git version
`git -v`
### 0.3. Choosing editor
- Sublime Text
- Atom
- Brackets
- Visual Studio Code
- Visual Studio
### 0.4. Choosing browser
- Chrome, react-devtools extension
- Firefox, react-devtools extension

## 1. Creating the Project
#### 1.0.1. Creating the Project
`npx create-react-app myprojectname`

#### 1.0.2. Project Structure
```
myproject
    ┗╸node_module
    ┗╸public
         favicon.ico
         index.html
         manifest.json
    ┗╸src
         App.css
         App.js
         App.test.js
         index.css
         index.js
         logo.svg
         registerServiceWorker.js
    .gitignore
    package.json
    package-lock.json
    README.md
```
##### 1.0.2.1. Important Files in the Project
- public/index.html 
<br/>This is the HTML file that is loaded by the browser. It contains an element in which the application is displayed and a _script_ element that loads the application's JavaScript files.
- src/index.js
<br/>This is the JavaScript file that is responsible for configuring and starting the React application. The file is used to add the Bootstrap CSS framework to the application in the next section.
- src/App.js
<br/>This is the React component, which contains the HTML content that will be displayed to the user and the JavaSctipt code required by the HTML. Components are the main building blocks in a React application, and you will see them used throughout this book.

#### 1.0.3. Adding the Bootstrap CSS Framework
##### 1.0.3.1 Installing Bootstrap
`cd myproject`
`npm install bootstrap`
##### 1.0.3.2 Including Bootstrap in the _index.js_ file in the _src_ folder
```
...
import 'bootstrap/dist/css/bootstrap.css';
...
````





