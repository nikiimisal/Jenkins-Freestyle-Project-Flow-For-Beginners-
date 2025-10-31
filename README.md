# Jenkins Freestyle Project Flow (For Beginners)

This guide will help you understand how Jenkins **Freestyle Projects** work — using a simple 4-job flow. The goal is to show how each job connects to the next in a basic CI/CD process.

---

## 🧩 Overview

We’ll create 4 Jenkins Freestyle Jobs:

1. **Pull Job** → Fetch the latest code from GitHub
2. **Build Job** → Build or compile the project
3. **Test Job** → Run automated tests
4. **Deploy Job** → Deploy the tested code to your environment

Each job triggers the next one automatically, forming a continuous flow.

---

## 🚀 Job 1 — Pull Job

**Purpose:** To pull the latest code from the GitHub repository.

**Steps:**

1. Go to Jenkins Dashboard → Click **New Item** → Select **Freestyle Project** → Name it `pull-job`.
2. Under **Source Code Management**, select **Git**.
3. Add your repository URL (e.g., `https://github.com/yourusername/yourrepo.git`).
4. Choose the branch (usually `main`).
5. Leave the **Build Steps** empty (this job only pulls code).
6. Under **Post-build Actions**, select **Build other projects** → Enter `build-job`.
7. Click **Save**.

➡️ Whenever this job runs, it will automatically trigger the **Build Job** next.

---

## ⚙️ Job 2 — Build Job

**Purpose:** To build or prepare the project for testing.

**Steps:**

1. Create another Freestyle Project → Name it `build-job`.
2. (Optional) In **Build Triggers**, choose **Build after other projects are built** → Enter `pull-job`.
3. In **Build Steps**, you can add commands for compiling or preparing files (for example, `echo "build successfullu"` or zipping the project folder).
4. Under **Post-build Actions**, select **Build other projects** → Enter `test-job`.
5. Click **Save**.

➡️ After building, this job will trigger the **Test Job**.

---

## 🧪 Job 3 — Test Job

**Purpose:** To test the built project and ensure everything works fine.

**Steps:**

1. Create a new Freestyle Project → Name it `test-job`.
2. (Optional) In **Build Triggers**, select **Build after other projects are built** → Enter `build-job`.
3. In **Build Steps**, add commands or scripts to run your test cases (e.g.,`echo "test successfull"` unit tests or basic checks).
4. Under **Post-build Actions**, select **Build other projects** → Enter `deploy-job`.
5. Click **Save**.

➡️ If tests are successful, this job will trigger the **Deploy Job**.

---

## 🚢 Job 4 — Deploy Job

**Purpose:** To deploy the application after all previous jobs have succeeded.

**Steps:**

1. Create a Freestyle Project → Name it `deploy-job`.
2. (Optional) In **Build Triggers**, choose **Build after other projects are built** → Enter `test-job`.
3. In **Build Steps**, add commands for deployment (like`echo "application deploy successfully`, copying files, restarting a service, or updating a web server).
4. Save and run the pipeline.

---

## 🔁 Flow Summary

```
Pull Job  →  Build Job  →  Test Job  →  Deploy Job
```

Each job connects to the next using **Post-build Actions → Build other projects**. This creates a simple but effective CI/CD chain — perfect for beginners to understand Jenkins Freestyle Projects.

---

✅ **Tip:** Once you’re comfortable with this flow, you can later switch to a single Jenkinsfile (Declarative Pipeline) to automate everything in one place.
