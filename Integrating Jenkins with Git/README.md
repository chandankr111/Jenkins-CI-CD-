# 🚀 Jenkins + Gitea Webhook Integration (Python App)

## 📌 Objective

Learn how to integrate **Jenkins** with **Gitea** to enable **automated builds** using webhooks.
Whenever code is pushed to the repository, Jenkins should automatically trigger a build.

---

## 🧰 Tools Used

* Jenkins (CI/CD automation)
* Gitea (Git repository hosting)
* Python (Flask app)
* Git

---

## 📁 Project Overview

This project contains a simple Python Flask application (`app.py`) and is configured to build automatically using Jenkins whenever changes are pushed to the repository.

---

## ⚙️ Jenkins Setup

1. Access Jenkins dashboard

   * URL: `<your-jenkins-url>`
   * Username: `admin`
   * Password: `Adm!n321`

2. Verify the job:

   * Job Name: `python-app`

3. Ensure configuration:

   * Enable: **Build when a change is pushed to Gitea**

---

## 🗂️ Gitea Repository Setup

1. Login to Gitea

   * Username: `max`
   * Password: `Max_pass123`

2. Open repository:

   ```
   max / jenkins-project
   ```

---

## 🔗 Webhook Configuration

1. Go to:

   ```
   Settings → Webhooks → Add Webhook
   ```

2. Configure:

   * Type: Gitea/Gogs
   * Target URL:

     ```
     https://<jenkins-url>/gogs-webhook/?job=python-app
     ```

3. Save webhook

---

## 🧪 Testing the Integration

1. Make a change in the repository:

   * Edit `app.py` or `README.md`

2. Push changes:

   ```bash
   git add .
   git commit -m "test webhook"
   git push
   ```

3. Observe Jenkins:

   * Navigate to `python-app`
   * Check **Build History**

---

## ✅ Results

* ✔️ Webhook successfully created
* ✔️ Jenkins build triggered automatically after code push

---

## 📸 Screenshots Portfolio

### 1) Step 1
![Screenshot 1](Images/Screenshot%202026-04-27%20104215.png)

### 2) Step 2
![Screenshot 2](Images/Screenshot%202026-04-27%20161839.png)

### 3) Step 3
![Screenshot 3](Images/Screenshot%202026-04-27%20161918.png)

### 4) Step 4
![Screenshot 4](Images/Screenshot%202026-04-27%20161953.png)

### 5) Step 5
![Screenshot 5](Images/Screenshot%202026-04-27%20162456.png)

### 6) Step 6
![Screenshot 6](Images/Screenshot%202026-04-27%20162728.png)

### 7) Step 7
![Screenshot 7](Images/Screenshot%202026-04-27%20162759.png)

### 8) Step 8
![Screenshot 8](Images/Screenshot%202026-04-27%20163046.png)

### 9) Step 9
![Screenshot 9](Images/Screenshot%202026-04-27%20163319.png)

### 10) Step 10
![Screenshot 10](Images/Screenshot%202026-04-27%20163348.png)

### 11) Step 11
![Screenshot 11](Images/Screenshot%202026-04-27%20163401.png)

### 12) Step 12
![Screenshot 12](Images/Screenshot%202026-04-27%20163428.png)

---

## 🧠 Key Learnings

* Jenkins can be integrated with Git repositories using webhooks
* Webhooks allow real-time automation of CI/CD pipelines
* Proper webhook URL format is critical:

  ```
  /gogs-webhook/?job=python-app
  ```
* Permissions in Gitea are required to access repository settings

---

## ⚠️ Issues Faced

* Could not access Jenkins due to **HTTP 431 error**

  * Resolved by clearing browser cookies / using incognito mode

* “Settings” tab not visible in Gitea

  * Resolved by logging in as repository owner (`max`)

---

## 🎉 Conclusion

Successfully configured a webhook between Gitea and Jenkins, enabling automated builds on every code push. This demonstrates a basic CI/CD workflow.

---
