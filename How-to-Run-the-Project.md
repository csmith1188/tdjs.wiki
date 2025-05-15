# How to Run the Project

This page provides a step-by-step guide on how to run and access the `tdjs` project using GitHub Desktop, VSCode, and bash commands.

---

## Prerequisites

Before running the project, ensure you have the following installed on your system:
- **GitHub Desktop**
- **VSCode**
- **Node.js** (Version 14.x or higher)
- **npm** (Comes bundled with Node.js)
- **Bash** (For Windows, install Git Bash or use WSL)

Additionally, install the following VSCode extensions for a smoother experience:
- **ESLint**
- **Prettier**
- **SQLite Viewer**

---

## Steps to Run the Project

### 1. Clone the Repository Using GitHub Desktop
1. Open **GitHub Desktop** and log in with your GitHub account.
2. Click **File > Clone Repository**, or use the `Clone a Repository` button on the main screen.
3. In the **URL** tab, paste the repository URL: [https://github.com/csmith1188/tdjs.git](https://github.com/csmith1188/tdjs.git)
4. Choose a local folder where you want to store the repository and click **Clone**.
5. Once the repository is cloned, click the **Open in Visual Studio Code** button in GitHub Desktop to open the project in VSCode.

---

### 2. Install Dependencies
1. Open the **Terminal** in VSCode (`Ctrl + ~` or `Cmd + ~` on macOS).
2. Run the command to install all required dependencies.

**Insert Code Here**: Bash command to install dependencies.

---

### 3. Set Up the Environment
1. Create a `.env` file in the root directory of the project.
2. Add the necessary environment variables to the file.

**Insert Code Here**: Bash command to create the `.env` file.

**Insert Code Here**: Environment variable values to add to the `.env` file.

---

### 4. Run the Project
1. Start the application using the terminal in VSCode.
2. Open your browser and navigate to the localhost URL to access the project.

**Insert Code Here**: Bash command to start the application.

**Insert Code Here**: Localhost URL to access the project.

---

## Debugging in VSCode

To debug the project in VSCode:
1. Go to the **Run and Debug** tab on the left sidebar or press the appropriate shortcut.
2. Create a `launch.json` file if one doesn’t already exist.
3. Modify the `launch.json` file with the necessary configuration.

**Insert Code Here**: JSON configuration for `launch.json`.

4. Start debugging by clicking the green **Run** button in the "Run and Debug" panel.

---

## Troubleshooting

- If you encounter missing dependencies, reinstall them.
- Double-check the `.env` file for any missing or incorrectly configured variables.
- If the default port is in use, update the `PORT` environment variable and restart the application.

**Insert Code Here**: Bash command to reinstall dependencies.

---

## Additional Notes

- The default port for the application is `3000`, but you can customize it by changing the `PORT` value in the `.env` file.
- Use the **SQLite Viewer** extension in VSCode or a standalone SQLite management tool to inspect the database, if necessary.

For further assistance, refer to the repository's documentation or raise an issue on the [GitHub Issues page](https://github.com/csmith1188/tdjs/issues).