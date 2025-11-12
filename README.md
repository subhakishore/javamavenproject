# Maven Demo CI/CD Pipeline

This is a simple **Java Maven project** to demonstrate a **Jenkins Declarative Pipeline** for CI/CD.

### 🧱 Stages in Pipeline
1. Checkout code from GitHub
2. Build using Maven
3. Run Unit Tests (JUnit)
4. Package the JAR
5. Deploy to local directory (/tmp/deploy)

---

### 🚀 Setup Instructions

#### 1️⃣ Clone & push to GitHub
```bash
git init
git add .
git commit -m "Initial commit - Maven CI/CD"
git branch -M main
git remote add origin https://github.com/<your-username>/maven-demo.git
git push -u origin main
```

#### 2️⃣ Jenkins Configuration
- Install plugins: Git, Maven Integration, Pipeline
- Add Maven tool named `Maven3` and JDK tool named `jdk11`
- Create a Pipeline job using "Pipeline script from SCM"
- Repo URL: `https://github.com/<your-username>/maven-demo.git`
- Branch: `*/main`
- Script path: `Jenkinsfile`

#### 3️⃣ Trigger build
- Use GitHub webhook: `http://<jenkins-server>:8080/github-webhook/`
