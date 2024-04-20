# Installation Guide for Node.js, Express.js, and Vite, Mysql

This comprehensive guide covers the installation of Node.js, setting up a basic Express.js server, and using Vite for modern web development. It also includes instructions on using npm (Node Package Manager) to handle project dependencies.

## Installing Concurrently to run NPM run dev and node main.js

```bash
npm install concurrently --save-dev

```

### Config package.json

```json

{
  "scripts": {
    "dev": "nodemon main.js",   // This will run main.js with nodemon
    "main-cmd": "node main.js", // This will run main.js with node
    "start": "concurrently \"npm run dev\" \"npm run main-cmd\""
  }
}
```


```bash
npm start
```
## Installing MySql and mysql2 (Client)

```bash
npm install mysql2
```

## Installing HeidiSQL

## Installing Node.js

Node.js is a runtime environment that allows you to run JavaScript on the server side.

### Windows, Linux, and macOS:

1. **Download Node.js:**

   Visit [Node.js official website](https://nodejs.org/) and download the installer for your operating system. Node.js LTS (Long Term Support) version is recommended for most users.

2. **Run the installer:**

   Execute the downloaded file and follow the instructions to install Node.js. The installer includes npm, so it will be installed alongside Node.js.

3. **Verify installation:**

   Open your terminal or command prompt and type the following commands to check if Node.js and npm are installed correctly.

   ```bash
   node -v
   npm -v
   ```

   These commands should return the versions of Node.js and npm installed on your system.

## Setting Up Express.js

Express.js is a minimal and flexible Node.js web application framework that provides a robust set of features to develop web and mobile applications.

1. **Create a new directory for your project and navigate into it:**

   ```bash
   mkdir my-express-app
   cd my-express-app
   ```

2. **Initialize a new npm project:**

   ```bash
   npm init -y
   ```

   This command creates a `package.json` file with default values.

3. **Install Express.js:**

   ```bash
   npm install express
   ```

4. **Create your Express server:**

   Create a file named `app.js` in the root of your project directory and add the following code:

   ```javascript
   const express = require('express');
   const app = express();

   app.get('/', (req, res) => {
       res.send('Hello World!');
   });

   const PORT = process.env.PORT || 3000;
   app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
   ```

5. **Start your Express server:**

   ```bash
   node app.js
   ```

   Visit `http://localhost:3000` in your browser to see the 'Hello World!' message.
## Installing dotenv
```bash
npm install dotenv
 ```
## Installing Vite

Vite is a modern frontend build tool that significantly improves the frontend development experience.

1. **Install Vite:**

   ```bash
   npm create vite@latest
   ```

   Follow the prompts to set up your project. You can choose from a variety of templates (e.g., Vanilla, Vue, React).

2. **Navigate into your Vite project directory:**

   ```bash
   cd your-vite-project
   ```

3. **Install dependencies:**

   ```bash
   npm install
   ```

4. **Start the Vite server:**

   ```bash
   npm run dev
   ```

   This command will start the development server. By default, Vite serves at `http://localhost:3000`, but it will automatically choose another port if 3000 is already in use.

## Essential NPM Commands

NPM is used to manage dependencies and run scripts in a Node.js environment. Here are some essential npm commands:

- **Install all dependencies** listed in `package.json`:

  ```bash
  npm install
  ```

- **Install a package and add it to `package.json` dependencies:**

  ```bash
  npm install <package-name> --save
  ```

- **Install a package globally:**

  ```bash
  npm install -g <package-name>
  ```

- **Uninstall a package:**

  ```bash
  npm uninstall <package-name>
  ```

- **Update a package to the latest version:**

  ```bash
  npm update <package-name>
  ```

- **List installed packages:**

  ```bash
  npm list
  ```

- **Run a script defined in `package.json`:**

  ```bash
  npm run <script-name>
  ```

## Deploying Your Application

To deploy your application, you can use platforms like Heroku, Vercel, or Netlify. Here's a brief on how to deploy using Heroku:

1. **Install the Heroku CLI:**

   Download and install from [Heroku's website](https://devcenter.heroku.com/articles/heroku-cli).

2. **Log in to Heroku:**

   ```bash
   heroku login
   ``

`

3. **Create a Heroku app:**

   ```bash
   heroku create
   ```

4. **Deploy your app:**

   Make sure your code is committed to Git, then run:

   ```bash
   git push heroku master
   ```

5. **Open your app:**

   ```bash
   heroku open
   ```

To check if Node.js and Express.js are installed correctly in your project directory, you can follow these steps:

### 1. Verify Node.js Installation

First, ensure that Node.js is installed globally on your system:

```bash
node -v
```

This command should return the version of Node.js installed, such as `v16.13.1`. If you see a version number, it means Node.js is installed properly.

### 2. Check for Express in Your Project

Next, you need to check if Express.js is installed in your specific project folder. Here’s how you can do that:

#### Navigate to Your Project Directory

Open a terminal or command prompt, and navigate to your project directory:

```bash
cd path/to/your/project
```

Replace `path/to/your/project` with the actual path to your project folder.

#### Check Installed Packages

Once you are in the project directory, you can list all installed npm packages, including Express, by running:

```bash
npm list
```

This command displays the tree of installed packages. To specifically check for Express:

```bash
npm list express
```

This will show you whether Express is installed in the current project and its version. If Express is installed, it will appear in the list along with its version number. If it is not installed, you will see a message indicating that it is not found in the list.

### 3. Test Your Express Application

Finally, the best way to check if Express is correctly set up is to run a simple Express server. Here's a basic example you can use if you don't have one set up:

Create a file named `app.js` in your project directory and add the following code:

```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send('Hello World!');
});

const PORT = 3000;
app.listen(PORT, () => console.log(`Server running on http://localhost:${PORT}`));
```

Save this file and run it using Node.js:

```bash
node app.js
```

If everything is set up correctly, you should see the message `Server running on http://localhost:3000` in your terminal. You can then open a web browser and go to `http://localhost:3000` to see if "Hello World!" is displayed.

If you see the expected output, it means your Express server is running correctly, confirming that Express is installed properly in your project directory. PS C:\Users\torar\MyApps\hostinger\slowyou.io> npm list
slowyou.io@1.0.0 C:\Users\torar\MyApps\hostinger\slowyou.io
├── appwrite@14.0.0
├── dotenv@16.4.5
├── express@4.19.2
└── node@18.20.1