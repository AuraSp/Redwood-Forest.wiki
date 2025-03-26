<a id="top"></a>

## Getting Started

###### *Node.js / PNPM*
- Install Node.js:
  - Visit the official Node.js website: https://nodejs.org/
  - Choose the version suitable for your platform (LTS is recommended)
  - Download and install the Node.js pre-built installer
- Install PNPM (Package Manager):
  - Either run the following command to install PNPM globally:
  
    ```bash
    npm install -g pnpm
    ```
  - _**Or use other ways to install PNPM**_ -> [Installation](https://pnpm.io/installation).
<br>

###### *Verify Installation*
Once installed, check the versions of Node.js and PNPM to ensure everything is set up correctly:

- For Node.js:

    ```bash
    node -v
    ```

- For PNPM:

    ```bash
    pnpm -v
    ```
<br>

###### *Project Setup*
- Clone the Project

Clone the repository to your local machine using the following command:

###### *Inside terminal*

```bash
git clone git@github.com:AuraSp/Weather-App.git
```

- Navigate to the Project Directory

Change into the project directory:

###### *Inside terminal*

```bash
cd Weather-App
```
<br>

## **🚨 Important: Server Run Options**

#### To start the server, you have two options:
**1. Run using the built `dist` folder:**
    After building the project, you can simply run the server using

```bash
node dist/server.js
```

**2. Run in development mode:** Alternatively, you can run the server in development mode using 
```bash
pnpm run dev
```
for automatic reloading and development features.

<br>

> [!IMPORTANT]
> **Note:** Build and development setups will be explained separately!
Both methods require a `.env` file with the MongoDB connection information.

<br>

# Setup server side
> [!NOTE]
> **Run using the built dist folder**

<br>

###### *Build the project:*
- Before running the server, you need to build the project, which will transpile the code and create a dist folder with the compiled files.
  - Run the following command to build the project:

   ```bash
pnpm run build
   ```
  - This will generate the `dist` folder, which contains the production-ready code.

##### *Ensure you have a `.env` file:*
- The `.env` file should contain your MongoDB connection string to connect to the database and PORT. Make sure it's properly set up as follows:

   ```bash
MONGO_URI=mongodb+srv://your-username:your-password@cluster0.mongodb.net/your-database?retryWrites=true&w=majority
PORT=3001  # You can change this to any available port you prefer
   ```

- If you're using a local MongoDB instance, you can use this format instead:
   
   ```bash
MONGO_URI=mongodb://localhost:27017/your-database
   ```

###### *Run the server:*
- After building the project and ensuring your `.env` file is configured correctly, run the server using the following command:
  
   ```bash
node dist/server.js
  ```
This will start the server using the built `dist` folder. It’s typically used in **production environments.**

<br>

> [!NOTE]
> **Run in the development mode**

<br>

###### *Build the project:*
- Before running the server, you need to build the project, which will transpile the code and create a dist folder with the compiled files.
  - Run the following command to build the project:

  ```bash
  pnpm run build
  ```
  - This will generate the `dist` folder, which contains the production-ready code.

##### *Ensure you have a `.env` file:*

- The `.env` file should contain your MongoDB connection string to connect to the database. Make sure it's properly set up as follows:

   ```bash
   MONGO_URI=mongodb+srv://your-username:your-password@cluster0.mongodb.net/your-database?retryWrites=true&w=majority
   PORT=3001  # You can change this to any available port you prefer
   ```

- If you're using a local MongoDB instance, you can use this format instead:
   
   ```bash
   MONGO_URI=mongodb://localhost:27017/your-database
   ```

###### *Run the server:*
- After building the project and ensuring your `.env` file is configured correctly, run the server using the following command:
  
   ```bash
   node dist/server.js
  ```
This will start the server using the built `dist` folder. It’s typically used in **production environments.**

<br>

###### *Set up the `.env` file:*
- As with the production setup, you need a `.env` file with the MongoDB connection string. Ensure that it has the following:

```bash
  MONGO_URI=mongodb+srv://your-username:your-password@cluster0.mongodb.net/your-database?retryWrites=true&w=majority
```  
- For a local MongoDB instance:

```bash
MONGO_URI=mongodb://localhost:27017/your-database
```
<br>

###### *Install dependencies:*
- If you haven't already installed the project dependencies, run:

```bash
   pnpm install /or/ pnpm i
```

> **Note:** This will set up the necessary packages (Cors, Axios, Windston, Nodedemon etc.) for the project.

<br>

###### *Run the server in development mode:*
- To run the server in development mode  (using tools like `nodemon` or `ts-node`), run:

``bash
pnpm dev /or/ pnpm run dev
```

> **Note:** This will start the Vite development server and open the project in your default browser (http://localhost:5173/Redwood-Forest/).

<br>

# Setup client side
1. Open another Terminal inside project.
2. Install Dependencies ***(using PNPM only)***:

```bash
pnpm install /or/ pnpm i
```
> **Note:** This will set up the necessary packages (TypeScript, Bootstrap, SCSS, etc.) for the project.

4. Start the Development Server

```bash
pnpm dev /or/ pnpm run dev
```

> **Note:** This will start the Vite development server and open the project in your default browser (http://localhost:5173/Redwood-Forest/).

<br>

## Troubleshooting

&nbsp;&nbsp;&nbsp;&nbsp;_**React Version Issues:**_

If you experience issues related to React or mismatched versions, make sure you are using the correct React version specified in the package.json. You can use the following command to check the installed version:

```bash
pnpm list react
```

&nbsp;&nbsp;&nbsp;&nbsp;_**Clearing the Cache:**_

If you encounter issues related to pnpm, try clearing the cache and reinstalling the dependencies:

```bash
pnpm store prune
pnpm install
```

&nbsp;&nbsp;&nbsp;&nbsp;_**Accessing URL link:**_

  If the project doesn't open automatically in the browser, try accessing it manually at http://localhost:5173/Redwood-Forest/.
  Ensure that the required dependencies are installed and the server is running.

<p align="right"><a href="#top">Go to Top</a></p>