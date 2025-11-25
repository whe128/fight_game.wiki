# Installation and Setup Guide

## Overview
This guide provides detailed instructions to install, build, run, and test the game. It outlines the required dependencies, steps for setting up the development environment, and how to execute the game and test cases.

---

### 1. System Requirements
Ensure that the system where the game is being built meets the following requirements:

- **Operating System:** Windows 10/11, macOS, or Linux
- **Java Version:** JDK 17
- **Gradle Version:** 8.10.1 (The project uses Gradle Wrapper, so no manual installation is required)
- **Memory:** Minimum 4GB RAM
- **Storage:** Minimum 500MB free disk space

---

### 2. Dependencies

The following dependencies are required to build and run the project:
1. **Java Development Kit (JDK 17):**
   - Ensure JDK 17 is installed and added to your system's PATH.

2. **Gradle Build Tool:**
   - The project uses the Gradle Wrapper, so there is no need to install Gradle manually.

3. **Docker** (Optional but recommended for ease of setup):
   - Docker can be used to run the game in a containerized environment.
   - [Download and install Docker](https://docs.docker.com/get-docker/)

---

### 3. Cloning the Repository

**Clone the project repository:**
   ```bash
   git clone https://github.com/whe128/fight-game.git
   ```
<br>

### 4. Navigate to the Project Directory
   ```bash
   cd app
   ```
<br>

### 5. Building the Project
You can build the project either using Gradle directly or through Docker.
<br><br>

**5.1 Build Using Gradle**<br>
- *For Linux:* <br>

Make the Gradle Wrapper executable (For Unix-based systems):
   ```bash
   chmod +x gradlew
   ```
Build the project:
   ```bash
   ./gradlew build
   ```
<br>

- *For Windows:* <br>

Build the project:
   ```bash
   ./gradlew.bat build
   ```

**5.2 Build Using Docker**<br>
Build the Docker image:
```
docker build -t game-project .
```
Run the container:
```
docker run -it game-project
```
<br>

### 6. Running the Game
Once the project is built, you can run the game using one of the following methods.
<br><br>

**6.1 Running Locally with Java**<br>

copy the `save.json` file to this directory:
   ```
   build/libs
   ```

Navigate to the build directory:
   ```
   cd build/libs
   ```

Run the JAR file:
   ```
   java -jar app.jar
   ```
<br>

**6.2 Running the Game via Docker**

If using Docker, you can run the game inside a Docker container with the following command:
```
docker run -it game-project
```
This will start the game inside the container.
<br><br>

### 7. Testing the Game
Tests are included in the project, and you can execute them either with Gradle or within Docker.<br><br>
**7.1 Running Tests Using Gradle**<br>
Run all tests:
```
./gradlew test
```
View the test results: Test results can be found in:
```
build/reports/tests/test/index.html
```
<br>

**7.2 Running Tests Using Docker**<br>
If using Docker, you can run the tests inside the container:
```
docker run game-project ./gradlew test
```
<br>

### 8. Troubleshooting
Common Issues:
<br>
- Java not found: Ensure JDK 17 is installed and JAVA_HOME is set correctly.
- Permission Denied: For Unix-based systems, make sure the Gradle Wrapper has execute permissions (chmod +x gradlew).
- Docker build issues: Make sure Docker is installed and the Docker daemon is running.

**Useful Commands:**<br>
Clean the build:
```
./gradlew clean
```
Rebuild the project:
```
./gradlew build
```
###

