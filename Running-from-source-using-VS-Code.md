# Running Simbrain from Source Using VS Code

## 1. Prerequisites

### Java Development Kit (JDK)
Ensure you have a compatible JDK (version 11 or higher) installed and configured on your system. You can download it from the official [[Oracle website](https://www.oracle.com/java/)](https://www.oracle.com/java/) or an alternative like OpenJDK.

### VS Code
Download and install [[Visual Studio Code](https://code.visualstudio.com/)](https://code.visualstudio.com/).

### Gradle

#### Install Gradle using SDKMAN! (Recommended)
1. Install SDKMAN! by following the instructions on their [[website](https://sdkman.io/)](https://sdkman.io/).
2. Once SDKMAN! is installed, open your terminal and run:

   ```sh
   sdk install gradle
   ```

#### Verify Gradle Installation
To confirm Gradle is installed correctly, open a terminal and run:

   ```sh
   gradle -v
   ```

You should see the Gradle version displayed if it's installed correctly.


## 2. Fork and Clone the Repository

### Fork the Simbrain Repository
- Go to the [[Simbrain repository](https://github.com/simbrain/simbrain)](https://github.com/simbrain/simbrain) on GitHub.
- Click the **"Fork"** button to create your own copy of the repository on your GitHub account.

### Clone the Repository

#### Cloning with Terminal
1. Open your terminal and navigate to the desired location for the project.
2. Clone your forked repository using:

   ```sh
   git clone <your_github_repository_url>
   ```

   Replace `<your_github_repository_url>` with the actual URL of your forked repository.

#### Cloning with GitHub Desktop
1. Open **GitHub Desktop**.
2. Click on **"File" > "Clone Repository..."**.
3. Enter the URL of your forked Simbrain repository.
4. Click **"Clone"**.
5. Choose a local directory to clone the repository to.
6. Click **"Clone"**.

💡 **Remember:** Replace `<your_github_repository_url>` with the actual URL of your forked Simbrain repository.


## 3. Open the Project in VS Code
1. Open **VS Code**.
2. Go to **File > Open Folder** and select the directory where you cloned the Simbrain repository.


## 4. Build the Project
1. Open a terminal within VS Code (**Terminal > New Terminal**).
2. Navigate to the project's root directory (where the `build.gradle.kts` file is located). You can use the `cd` command:

   ```sh
   cd path/to/simbrain
   ```

3. Run the following command in the terminal to build the project:

   ```sh
   gradle build
   ```

This will compile the project using Gradle.


## 5. Run the Application
Once the build process is complete, run the following command in the terminal to execute the application:

   ```sh
   java -jar build/libs/Simbrain.jar
   ```

🎉 Your Simbrain application should now be running!