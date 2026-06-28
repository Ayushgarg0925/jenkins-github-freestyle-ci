# Jenkins Freestyle CI/CD Project Deployment Steps

## Step 1

Launch Ubuntu EC2 Instance

- Ubuntu 24.04
- t2.medium
- 20 GB Storage

Open Ports

22

8080

80

---

## Step 2

Install Java

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
```

Verify

```bash
java -version
```

---

## Step 3

Install Git

```bash
sudo apt install git -y
```

Verify

```bash
git --version
```

---

## Step 4

Install Jenkins

```bash
sudo apt update
sudo apt install jenkins -y
```

Enable Jenkins

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
```

Check Status

```bash
sudo systemctl status jenkins
```

Take Screenshot

✅ Jenkins Running

---

## Step 5

Open Browser

```
http://EC2-PUBLIC-IP:8080
```

Unlock Jenkins

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Install Suggested Plugins

Create Admin User

Take Screenshot

✅ Jenkins Dashboard

---

## Step 6

Create GitHub Repository

Repository Name

```
jenkins-freestyle-demo
```

Clone Repository

```bash
git clone https://github.com/username/jenkins-freestyle-demo.git
```

Create

index.html

Commit

Push

Take Screenshot

✅ GitHub Repository

---

## Step 7

Create Freestyle Job

Name

```
GitHub-Freestyle
```

---

## Step 8

Configure Job

Source Code Management

Git

Repository URL

```
https://github.com/username/jenkins-freestyle-demo.git
```

Branch

```
*/main
```

Save

Take Screenshot

✅ Job Configuration

---

## Step 9

Build Project

Click

Build Now

---

## Step 10

Open

Console Output

Expected

Finished: SUCCESS

Take Screenshot

✅ Console Output

---

## Step 11

Open

Build History

Verify

SUCCESS

Take Screenshot

✅ Build History

---

Deployment Completed Successfully.