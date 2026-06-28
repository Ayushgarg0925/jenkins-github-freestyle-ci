# Jenkins Freestyle CI Project with GitHub

## Project Overview

This project demonstrates how to integrate Jenkins with a GitHub repository using a Freestyle Job. Jenkins automatically clones the source code from GitHub and executes a build successfully.

This is one of the fundamental Continuous Integration (CI) projects used in DevOps.

---

# Architecture Diagram

```
                GitHub Repository
                        │
                        ▼
              Jenkins Freestyle Job
                        │
                        ▼
              Clone Source Code
                        │
                        ▼
                Checkout main Branch
                        │
                        ▼
                 Execute Build
                        │
                        ▼
                  Build SUCCESS
```

---

# Technologies Used

- AWS EC2 (Ubuntu 24.04 LTS)
- Jenkins
- Git
- GitHub
- Java 17

---

# AWS Services Used

- Amazon EC2
- Security Group

---

# Prerequisites

- AWS Account
- EC2 Ubuntu Instance
- Java 17
- Git
- Jenkins
- GitHub Account

---

# Project Workflow

1. Launch Ubuntu EC2 Instance
2. Install Java
3. Install Git
4. Install Jenkins
5. Unlock Jenkins
6. Create Admin User
7. Create GitHub Repository
8. Push Application Code
9. Create Jenkins Freestyle Job
10. Connect GitHub Repository
11. Build Project
12. Verify Build Success

---

# Screenshots

- Jenkins Running
- Jenkins Dashboard
- GitHub Repository
- Job Configuration
- Console Output
- Build History

---

# Project Structure

```
jenkins-freestyle-demo/

├── README.md
├── deployment-steps.md
├── index.html
└── screenshots/
```

---

# Cleanup

Delete Jenkins Job

Delete EC2 Instance

Delete GitHub Repository (Optional)

---

# Skills Learned

- Jenkins Installation
- Git Installation
- GitHub Integration
- Freestyle Jobs
- Continuous Integration
- Build Monitoring
- Console Output Analysis