# 🚀 CodeAlpha DevOps Internship – Task 3

# Java Application with Gradle Build Automation & CI/CD

## 📌 Project Overview

This project demonstrates the implementation of **Build Automation and Continuous Integration/Continuous Delivery (CI/CD)** using **Gradle** and **GitHub Actions**.

A simple Java application was developed and configured with Gradle for dependency management, automated builds, testing, and artifact generation. A GitHub Actions workflow was integrated to automatically build, test, and package the application whenever code is pushed to the repository.

---

## 🎯 Objectives

* Automate Java application builds using Gradle.
* Manage project dependencies efficiently.
* Implement unit testing using JUnit 5.
* Configure Continuous Integration using GitHub Actions.
* Generate deployment-ready JAR artifacts automatically.
* Follow modern DevOps best practices.

---

## 🛠️ Technology Stack

| Technology           | Purpose                 |
| -------------------- | ----------------------- |
| Java 17              | Application Development |
| Gradle 8.5           | Build Automation        |
| JUnit 5              | Unit Testing            |
| Apache Commons Lang3 | Utility Library         |
| SLF4J                | Logging Framework       |
| GitHub Actions       | CI/CD Automation        |
| Git & GitHub         | Version Control         |

---

## 📂 Project Structure

```text
CodeAlpha_Devops_Task3/
│
├── .github/
│   └── workflows/
│       └── gradle.yml
│
├── gradle/
│   └── wrapper/
│
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/codealpha/
│   │           └── App.java
│   │
│   └── test/
│       └── java/
│           └── com/codealpha/
│               └── AppTest.java
│
├── build.gradle
├── settings.gradle
├── gradlew
├── gradlew.bat
├── .gitignore
└── README.md
```

---

## ⚙️ Application Functionality

The application demonstrates:

* Java project structure using Gradle.
* External dependency integration.
* String manipulation using Apache Commons Lang.
* Automated testing with JUnit.
* Build artifact generation.

### Sample Output

```text
Original: hello devops world
Capitalized: Hello devops world
Gradle build working!
```

---

## 📦 Dependencies

Configured in `build.gradle`:

```gradle
dependencies {
    implementation 'org.apache.commons:commons-lang3:3.14.0'
    implementation 'org.slf4j:slf4j-simple:2.0.13'

    testImplementation 'org.junit.jupiter:junit-jupiter:5.10.2'
}
```

### Dependency Purpose

| Dependency           | Purpose                  |
| -------------------- | ------------------------ |
| Apache Commons Lang3 | String utility functions |
| SLF4J Simple         | Logging support          |
| JUnit 5              | Unit testing             |

---

## ▶️ Running the Project

### Clone Repository

```bash
git clone https://github.com/MaheeshVarma-Ugge/CodeAlpha_Devops3.git
cd CodeAlpha_Devops3
```

### Build Project

```bash
./gradlew build
```

### Run Application

```bash
./gradlew run
```

### Execute Tests

```bash
./gradlew test
```

### Generate JAR File

```bash
./gradlew jar
```

Generated artifact:

```text
build/libs/
```

---

## 🔄 CI/CD Pipeline Workflow

The GitHub Actions workflow automatically performs:

### Step 1: Checkout Repository

Retrieves the latest code from GitHub.

### Step 2: Setup Java Environment

Installs and configures Java 17.

### Step 3: Setup Gradle

Installs Gradle and configures build environment.

### Step 4: Build Application

```bash
gradle build
```

### Step 5: Run Unit Tests

```bash
gradle test
```

### Step 6: Generate JAR Artifact

Creates deployment-ready JAR files.

### Step 7: Upload Artifact

Stores generated JAR files as GitHub Actions artifacts.

---

## ⚡ GitHub Actions Workflow

```yaml
name: Java CI with Gradle

on:
  push:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - uses: gradle/actions/setup-gradle@v4

      - run: gradle build test

      - uses: actions/upload-artifact@v4
```

---

## 🧪 Test Cases

| Test Case                  | Status   |
| -------------------------- | -------- |
| testGetGreeting()          | ✅ Passed |
| testMainMethodRuns()       | ✅ Passed |
| testStringUtilsIsWorking() | ✅ Passed |

---

## 🎯 DevOps Concepts Demonstrated

| DevOps Principle       | Implementation         |
| ---------------------- | ---------------------- |
| Build Automation       | Gradle                 |
| Continuous Integration | GitHub Actions         |
| Continuous Delivery    | Artifact Generation    |
| Dependency Management  | Gradle + Maven Central |
| Automated Testing      | JUnit 5                |
| Version Control        | Git & GitHub           |

---

## 🐛 Troubleshooting

### Clean Build

```bash
./gradlew clean build
```

### Run Tests with Detailed Logs

```bash
./gradlew test --info
```

### Permission Error (Linux/Mac)

```bash
chmod +x gradlew
./gradlew build
```

---

## 📈 Learning Outcomes

* Gradle Build Automation
* Dependency Management
* Java Project Configuration
* Automated Testing with JUnit
* CI/CD Pipeline Setup
* GitHub Actions Workflow
* Artifact Management
* DevOps Best Practices

---

## 👨‍💻 Author

**Maheesh Varma Ugge**

B.Tech – Computer Science & Engineering (AI & ML)
SR University

---

## 📜 Internship Information

**CodeAlpha DevOps Internship**

### Task 3: Build Automation with Gradle

Successfully implemented a Java application using Gradle build automation, dependency management, automated testing, and GitHub Actions CI/CD pipeline for continuous integration and artifact delivery.
