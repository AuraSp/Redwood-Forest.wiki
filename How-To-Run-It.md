## Getting Started

###### *Node.js / PNPM*
- Install Node.js:
  - Visit the official Node.js website: https://nodejs.org/.
  - Choose the version suitable for your platform (LTS is recommended).
  - Download and install the Node.js pre-built installer.
- Install PNPM (Package Manager):
  - Run the following command to install PNPM globally:
  
    ```bash
    npm install -g pnpm
    ```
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

```bash
git@github.com:AuraSp/Redwood-Forest.git
```

- Navigate to the Project Directory

Change into the project directory:

```bash
cd Redwood-Forest
```
<br>

###### *Running the Project*
1. Open Visual Studio Code
2. Open Integrated Terminal
3. Install Dependencies *(using PNPM only)*:

```bash
pnpm install /or/ pnpm i
```
> **Note:** This will set up the necessary packages (React, TypeScript, SCSS, etc.) for the project.

4. Start the Development Server

```bash
pnpm dev /or/ pnpm run dev
```

> **Note:** This will start the Vite development server and open the project in your default browser (http://localhost:5173/Redwood-Forest/).

<br>

### *Troubleshooting*

    If the project doesn't open automatically in the browser, try accessing it manually at http://localhost:5173/Redwood-Forest/.
    Ensure that the required dependencies are installed and the server is running.