# Angular

### 0. Prerequisites:
 - Node.js
 - npm package manager

### 1. Angular CLI
> Angular CLI is used to create projects, generate application and library code, and perform a variety of ongoing development tests such as testing, bundling, and deployment.

`npm install -g @angular/cli`

### 2. Create a workspace and initial application
> A collection of Angular projects  (that is, applications and libraries ) powered by the Angular CLI that are typically co-located in a single source-control repository (git).

`ng new angular-tour-of-heroes`

### 3. Run the application

#### 3.1 Navigate to the workspace folder, such as angular-tour-of-heroes
`cd angular-tour-of-heroes`

#### 3.2 Run the "serve" command
`ng serve --open`
>The `ng serve` command launches the server, watches your files, and rebuilds the app as you make changes to those files.
>The `--open` (or just `-o`) option automatically opens your browser to `http://localhost:4200/`.

You should see the Welcome Angular page.

### 4. Angular components
>The page you see is the application shell. The shell is controlled by an Angular component named `AppComponent`.
_Components_ are the fundamental building blocks of Angular applications. They display data on the screen, listen to user input, and take action based on that input.



