# 🚀 Jenkins CI Pipeline for Python Application

## 📌 Project Overview

This project demonstrates how to set up a **Continuous Integration (CI) pipeline** using Jenkins for a Python application. The pipeline automates code retrieval, dependency installation, and testing whenever changes are made.

---

## 🎯 Objectives

* Create and configure a Jenkins Freestyle job
* Integrate Jenkins with a Git repository
* Automate build and testing process
* Understand core CI/CD concepts

---

## 🧰 Technologies Used

* Jenkins (CI/CD Automation)
* Git & GitHub
* Python (Flask)
* Pytest (Testing framework)
* Linux (Shell commands)

---

## ⚙️ Jenkins Job Configuration

### 🔹 Job Details

* **Job Name:** `python-app`
* **Type:** Freestyle Project

---

### 🔹 Source Code Management

* Repository:

  ```
  https://github.com/kodekloudhub/jenkins-project.git
  ```

---

### 🔹 Build Steps

#### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

#### 2. Run Tests

```bash
pytest
```

---

## 🔄 CI Workflow

1. Jenkins pulls code from Git repository
2. Installs required dependencies
3. Executes test cases using Pytest
4. Displays build result (Success/Failure)

---

## 📸 Screenshots Portfolio

### 1) Step 1
![Screenshot 1](Images/Screenshot%202026-04-27%20170721.png)

### 2) Step 2
![Screenshot 2](Images/Screenshot%202026-04-27%20170825.png)

### 3) Step 3
![Screenshot 3](Images/Screenshot%202026-04-27%20171354.png)

### 4) Step 4
![Screenshot 4](Images/Screenshot%202026-04-27%20171407.png)

### 5) Step 5
![Screenshot 5](Images/Screenshot%202026-04-27%20171551.png)

### 6) Step 6
![Screenshot 6](Images/Screenshot%202026-04-27%20171604.png)

---

## ✅ Results

* ✔️ Successfully created Jenkins Freestyle job
* ✔️ Automated dependency installation
* ✔️ Executed test cases using Pytest
* ✔️ Build completed successfully

---

## 🧠 Key Learnings

* Basics of Jenkins job configuration
* How CI pipelines automate workflows
* Importance of testing in software development
* Using shell commands (`sh`) inside Jenkins


## 🎉 Conclusion

This project demonstrates a simple yet effective CI pipeline using Jenkins. It highlights how automation improves development efficiency by ensuring code is continuously tested and validated.

---

## 📬 Contact

Feel free to connect or reach out for collaboration!

---
