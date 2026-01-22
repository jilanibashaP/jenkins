# Jenkins CI/CD Interview Guide 🚀
## For Node.js & Spring Boot Developers

---

## ✅ What is Jenkins?

**Jenkins** is an **open-source CI/CD automation server** used to:
- Build applications automatically
- Run tests on every commit
- Run lint checks and code quality scans
- Create production builds
- Deploy to servers (VM / AWS / Docker / Kubernetes)

**Interview Answer:**
> "Jenkins is an automation server that helps us implement CI/CD pipelines. It automatically builds, tests, and deploys our code whenever we push changes to our repository. Unlike GitHub Actions which runs on GitHub's infrastructure, Jenkins is self-hosted, giving us complete control over our build environment."

---

## ✅ Jenkins vs `.yml` (GitHub Actions / GitLab CI)

### Example `.yml` Pipeline
```yml
steps:
  - npm install / mvn clean install
  - npm test / mvn test
  - npm run build / mvn package
  - deploy
```

### Jenkins Equivalent (Jenkinsfile)
In Jenkins, we use a file called **Jenkinsfile** (Groovy syntax).

**Interview Question:** *"Have you worked with Jenkins? How is it different from GitHub Actions?"*

**Answer:**
> "Yes, I've worked with both. The main differences are:
> - **Hosting**: Jenkins is self-hosted on our servers, while GitHub Actions runs on GitHub's cloud
> - **Syntax**: Jenkins uses Jenkinsfile (Groovy), while GitHub Actions uses YAML
> - **Flexibility**: Jenkins has 3000+ plugins and complete customization
> - **Cost**: Jenkins is free but requires infrastructure maintenance, GitHub Actions charges per usage
> 
> In my experience, Jenkins is better for enterprise environments where we need control over sensitive data and complex workflows."

---

# 📘 Part 1: Node.js Applications

## ✅ Basic Jenkinsfile Example (Node.js)

Create a file named: 📌 `Jenkinsfile`

```groovy
pipeline {
  agent any

  tools {
    nodejs 'NodeJS 18'  // Configure in Jenkins Global Tool Configuration
  }

  stages {
    stage('Install') {
      steps {
        sh 'npm install'
      }
    }

    stage('Test') {
      steps {
        sh 'npm test'
      }
    }

    stage('Build') {
      steps {
        sh 'npm run build'
      }
    }
  }

  post {
    success {
      echo 'Build succeeded!'
    }
    failure {
      echo 'Build failed!'
    }
  }
}
```

## ✅ Real-World Example: Complete Node.js API Pipeline

```groovy
pipeline {
  agent any

  tools {
    nodejs 'NodeJS 18'
  }

  environment {
    APP_NAME = 'user-service'
    DEPLOY_ENV = 'production'
    SLACK_CHANNEL = '#deployments'
  }

  stages {
    stage('Checkout') {
      steps {
        git branch: 'main', 
            url: 'https://github.com/company/user-service.git',
            credentialsId: 'github-credentials'
      }
    }

    stage('Install Dependencies') {
      steps {
        sh 'npm ci'
      }
    }

    stage('Lint & Code Quality') {
      steps {
        sh 'npm run lint'
        sh 'npm run format:check'
      }
    }

    stage('Unit Tests') {
      steps {
        sh 'npm run test:unit'
      }
    }

    stage('Integration Tests') {
      steps {
        sh 'npm run test:integration'
      }
    }

    stage('Build') {
      steps {
        sh 'npm run build'
      }
    }

    stage('Security Scan') {
      steps {
        sh 'npm audit --audit-level=moderate'
      }
    }

    stage('Deploy to Production') {
      when {
        branch 'main'
      }
      steps {
        sh '''
          ssh user@production-server << EOF
            cd /var/www/user-service
            git pull origin main
            npm ci
            npm run build
            pm2 restart user-service
          EOF
        '''
      }
    }
  }

  post {
    success {
      slackSend(
        channel: env.SLACK_CHANNEL,
        color: 'good',
        message: "✅ ${env.APP_NAME} deployed successfully"
      )
    }
    failure {
      slackSend(
        channel: env.SLACK_CHANNEL,
        color: 'danger',
        message: "❌ ${env.APP_NAME} deployment failed!"
      )
    }
  }
}
```

## ✅ Node.js with Docker

```groovy
pipeline {
  agent any

  environment {
    DOCKER_IMAGE = 'mycompany/node-app'
    DOCKER_TAG = "${env.BUILD_NUMBER}"
  }

  stages {
    stage('Build Docker Image') {
      steps {
        sh """
          docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} .
          docker tag ${DOCKER_IMAGE}:${DOCKER_TAG} ${DOCKER_IMAGE}:latest
        """
      }
    }

    stage('Push to Registry') {
      steps {
        withCredentials([usernamePassword(
          credentialsId: 'docker-hub-credentials',
          usernameVariable: 'DOCKER_USER',
          passwordVariable: 'DOCKER_PASS'
        )]) {
          sh """
            echo \$DOCKER_PASS | docker login -u \$DOCKER_USER --password-stdin
            docker push ${DOCKER_IMAGE}:${DOCKER_TAG}
            docker push ${DOCKER_IMAGE}:latest
          """
        }
      }
    }

    stage('Deploy Container') {
      steps {
        sh """
          docker stop my-node-app || true
          docker rm my-node-app || true
          docker run -d \\
            --name my-node-app \\
            -p 3000:3000 \\
            --restart unless-stopped \\
            -e NODE_ENV=production \\
            ${DOCKER_IMAGE}:${DOCKER_TAG}
        """
      }
    }
  }
}
```

---

# ☕ Part 2: Spring Boot Applications

## ✅ Basic Jenkinsfile (Spring Boot with Maven)

```groovy
pipeline {
  agent any

  tools {
    maven 'Maven 3.9'
    jdk 'JDK 17'
  }

  stages {
    stage('Checkout') {
      steps {
        git branch: 'main',
            url: 'https://github.com/company/spring-app.git'
      }
    }

    stage('Build') {
      steps {
        sh 'mvn clean package -DskipTests'
      }
    }

    stage('Test') {
      steps {
        sh 'mvn test'
      }
    }

    stage('Package') {
      steps {
        sh 'mvn package'
      }
    }
  }

  post {
    success {
      archiveArtifacts artifacts: '**/target/*.jar', fingerprint: true
    }
  }
}
```

**Interview Question:** *"Explain a Spring Boot Jenkins pipeline"*

**Answer:**
> "For Spring Boot, the pipeline is similar but uses Maven/Gradle instead of npm:
> 
> 1. **Checkout**: Pull code from repository
> 2. **Build**: Run `mvn clean package` to compile and create JAR
> 3. **Test**: Execute unit tests with `mvn test`
> 4. **Package**: Create executable JAR file
> 5. **Archive**: Store JAR as Jenkins artifact for deployment
> 
> The key difference from Node.js is we're creating a JAR file instead of building static assets."

## ✅ Complete Spring Boot Production Pipeline

```groovy
pipeline {
  agent any

  tools {
    maven 'Maven 3.9'
    jdk 'JDK 17'
  }

  environment {
    APP_NAME = 'spring-boot-api'
    JAR_NAME = 'app.jar'
    DEPLOY_PATH = '/opt/applications'
  }

  stages {
    stage('Checkout') {
      steps {
        git branch: 'main',
            url: 'https://github.com/company/spring-boot-api.git',
            credentialsId: 'github-credentials'
      }
    }

    stage('Build & Package') {
      steps {
        sh 'mvn clean package -DskipTests'
      }
    }

    stage('Unit Tests') {
      steps {
        sh 'mvn test'
      }
      post {
        always {
          junit '**/target/surefire-reports/*.xml'
        }
      }
    }

    stage('Integration Tests') {
      steps {
        sh 'mvn verify -Dskip.unit.tests=true'
      }
    }

    stage('Code Quality Analysis') {
      steps {
        withSonarQubeEnv('SonarQube') {
          sh 'mvn sonar:sonar'
        }
      }
    }

    stage('Security Scan') {
      steps {
        sh 'mvn dependency-check:check'
      }
    }

    stage('Build Docker Image') {
      steps {
        sh """
          docker build -t ${APP_NAME}:${BUILD_NUMBER} .
          docker tag ${APP_NAME}:${BUILD_NUMBER} ${APP_NAME}:latest
        """
      }
    }

    stage('Deploy to Server') {
      steps {
        sh """
          ssh deploy@production-server << EOF
            sudo systemctl stop ${APP_NAME}
            sudo cp ${WORKSPACE}/target/*.jar ${DEPLOY_PATH}/${JAR_NAME}
            sudo systemctl start ${APP_NAME}
            sudo systemctl status ${APP_NAME}
          EOF
        """
      }
    }
  }

  post {
    success {
      emailext(
        subject: "✅ Build Success: ${env.JOB_NAME} - ${env.BUILD_NUMBER}",
        body: "Build completed successfully. Check: ${env.BUILD_URL}",
        to: 'team@company.com'
      )
    }
    failure {
      emailext(
        subject: "❌ Build Failed: ${env.JOB_NAME} - ${env.BUILD_NUMBER}",
        body: "Build failed. Check: ${env.BUILD_URL}",
        to: 'team@company.com'
      )
    }
    always {
      cleanWs()
    }
  }
}
```

**Interview Question:** *"Walk me through a production Spring Boot pipeline"*

**Answer:**
> "Our Spring Boot pipeline includes:
> 
> 1. **Build & Package**: Maven creates executable JAR with all dependencies
> 2. **Unit Tests**: Fast tests with Mockito, JUnit
> 3. **Integration Tests**: Tests with real database using Testcontainers
> 4. **SonarQube**: Code quality, code coverage, security hotspots
> 5. **Security Scan**: OWASP dependency checker for vulnerabilities
> 6. **Docker Build**: Containerize the JAR for consistent deployment
> 7. **Deploy**: Copy JAR to server and restart systemd service
> 8. **Notifications**: Email team on success/failure
> 
> The entire process ensures quality, security, and reliable deployments."

## ✅ Spring Boot with Gradle

```groovy
pipeline {
  agent any

  tools {
    gradle 'Gradle 8'
    jdk 'JDK 17'
  }

  stages {
    stage('Checkout') {
      steps {
        git branch: 'main',
            url: 'https://github.com/company/spring-app.git'
      }
    }

    stage('Build') {
      steps {
        sh './gradlew clean build'
      }
    }

    stage('Test') {
      steps {
        sh './gradlew test'
      }
      post {
        always {
          junit '**/build/test-results/test/*.xml'
        }
      }
    }

    stage('Package') {
      steps {
        sh './gradlew bootJar'
      }
    }

    stage('Archive') {
      steps {
        archiveArtifacts artifacts: '**/build/libs/*.jar'
      }
    }
  }
}
```

## ✅ Spring Boot Dockerfile Example

```dockerfile
# Dockerfile for Spring Boot
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

COPY target/*.jar app.jar

EXPOSE 8080

ENV JAVA_OPTS="-Xms512m -Xmx1024m"

ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

## ✅ Spring Boot + Docker Pipeline

```groovy
pipeline {
  agent any

  tools {
    maven 'Maven 3.9'
    jdk 'JDK 17'
  }

  environment {
    DOCKER_IMAGE = 'mycompany/spring-app'
    DOCKER_TAG = "${env.BUILD_NUMBER}"
    REGISTRY = 'docker.io'
  }

  stages {
    stage('Checkout') {
      steps {
        git branch: 'main',
            url: 'https://github.com/company/spring-app.git'
      }
    }

    stage('Build JAR') {
      steps {
        sh 'mvn clean package -DskipTests'
      }
    }

    stage('Run Tests') {
      steps {
        sh 'mvn test'
      }
    }

    stage('Build Docker Image') {
      steps {
        sh """
          docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} .
          docker tag ${DOCKER_IMAGE}:${DOCKER_TAG} ${DOCKER_IMAGE}:latest
        """
      }
    }

    stage('Push to Docker Hub') {
      steps {
        withCredentials([usernamePassword(
          credentialsId: 'docker-hub-creds',
          usernameVariable: 'USER',
          passwordVariable: 'PASS'
        )]) {
          sh """
            echo \$PASS | docker login -u \$USER --password-stdin
            docker push ${DOCKER_IMAGE}:${DOCKER_TAG}
            docker push ${DOCKER_IMAGE}:latest
          """
        }
      }
    }

    stage('Deploy') {
      steps {
        sh """
          docker stop spring-app || true
          docker rm spring-app || true
          docker run -d \\
            --name spring-app \\
            -p 8080:8080 \\
            -e SPRING_PROFILES_ACTIVE=prod \\
            -e DB_HOST=prod-db.example.com \\
            --restart unless-stopped \\
            ${DOCKER_IMAGE}:${DOCKER_TAG}
        """
      }
    }
  }

  post {
    always {
      sh 'docker logout'
      cleanWs()
    }
  }
}
```

**Interview Question:** *"How do you deploy Spring Boot applications using Docker?"*

**Answer:**
> "Our Spring Boot Docker deployment:
> 
> 1. **Build JAR**: Maven creates the executable JAR
> 2. **Dockerfile**: Uses OpenJDK base image, copies JAR, sets up JVM options
> 3. **Build Image**: Create Docker image with the JAR embedded
> 4. **Push**: Upload to Docker registry (Docker Hub/ECR)
> 5. **Deploy**: Pull and run container with environment variables for database connection, active profile, etc.
> 
> Benefits:
> - Consistent environment across dev/staging/prod
> - Easy rollback to previous versions
> - Isolated dependencies
> - Simple scaling with multiple containers"

## ✅ Spring Boot Multi-Environment Pipeline

```groovy
pipeline {
  agent any

  tools {
    maven 'Maven 3.9'
    jdk 'JDK 17'
  }

  parameters {
    choice(
      name: 'ENVIRONMENT',
      choices: ['dev', 'staging', 'production'],
      description: 'Select deployment environment'
    )
    choice(
      name: 'SPRING_PROFILE',
      choices: ['dev', 'staging', 'prod'],
      description: 'Spring Boot profile'
    )
  }

  environment {
    APP_NAME = 'spring-boot-api'
  }

  stages {
    stage('Checkout') {
      steps {
        git branch: 'main',
            url: 'https://github.com/company/spring-app.git'
      }
    }

    stage('Build') {
      steps {
        sh "mvn clean package -DskipTests -Dspring.profiles.active=${params.SPRING_PROFILE}"
      }
    }

    stage('Test') {
      steps {
        sh 'mvn test'
      }
    }

    stage('Deploy to Dev') {
      when {
        expression { params.ENVIRONMENT == 'dev' }
      }
      steps {
        sh """
          scp target/*.jar deploy@dev-server:/opt/apps/
          ssh deploy@dev-server 'sudo systemctl restart ${APP_NAME}'
        """
      }
    }

    stage('Deploy to Staging') {
      when {
        expression { params.ENVIRONMENT == 'staging' }
      }
      steps {
        sh """
          scp target/*.jar deploy@staging-server:/opt/apps/
          ssh deploy@staging-server 'sudo systemctl restart ${APP_NAME}'
        """
      }
    }

    stage('Deploy to Production') {
      when {
        expression { params.ENVIRONMENT == 'production' }
      }
      steps {
        input message: 'Deploy to production?', ok: 'Deploy'
        sh """
          scp target/*.jar deploy@prod-server:/opt/apps/
          ssh deploy@prod-server 'sudo systemctl restart ${APP_NAME}'
        """
      }
    }
  }

  post {
    success {
      echo "Deployed to ${params.ENVIRONMENT} successfully!"
    }
  }
}
```

**Interview Question:** *"How do you handle multiple environments in Spring Boot pipelines?"*

**Answer:**
> "We use several strategies:
> 
> 1. **Spring Profiles**: Different application.yml files (application-dev.yml, application-prod.yml)
> 2. **Jenkins Parameters**: Let user select environment at build time
> 3. **Conditional Stages**: Deploy to different servers based on environment
> 4. **Environment Variables**: Pass DB_HOST, API_KEYS via Docker/systemd
> 5. **Manual Approval**: Production deployments require explicit approval
> 
> Example: Dev deploys automatically, Staging needs code review merge, Production needs manual Jenkins approval."

## ✅ Spring Boot with Kubernetes

```groovy
pipeline {
  agent any

  tools {
    maven 'Maven 3.9'
    jdk 'JDK 17'
  }

  environment {
    IMAGE_NAME = 'spring-app'
    IMAGE_TAG = "${env.BUILD_NUMBER}"
    REGISTRY = 'myregistry.io'
  }

  stages {
    stage('Build JAR') {
      steps {
        sh 'mvn clean package -DskipTests'
      }
    }

    stage('Test') {
      steps {
        sh 'mvn test'
      }
    }

    stage('Build & Push Docker Image') {
      steps {
        sh """
          docker build -t ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} .
          docker push ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
        """
      }
    }

    stage('Deploy to Kubernetes') {
      steps {
        withKubeConfig([credentialsId: 'kubeconfig']) {
          sh """
            kubectl set image deployment/spring-app \\
              spring-app=${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} \\
              --record
            kubectl rollout status deployment/spring-app
            kubectl get pods -l app=spring-app
          """
        }
      }
    }
  }

  post {
    failure {
      sh 'kubectl rollout undo deployment/spring-app'
    }
  }
}
```

## ✅ Spring Boot systemd Service File

```ini
# /etc/systemd/system/spring-app.service
[Unit]
Description=Spring Boot Application
After=syslog.target network.target

[Service]
User=appuser
ExecStart=/usr/bin/java -jar /opt/apps/app.jar
SuccessExitStatus=143
Environment="SPRING_PROFILES_ACTIVE=prod"
Environment="JAVA_OPTS=-Xms512m -Xmx1024m"

[Install]
WantedBy=multi-user.target
```

---

# 🔄 Comparison: Node.js vs Spring Boot Pipelines

## Node.js Pipeline Structure
```groovy
stage('Install') { sh 'npm install' }
stage('Test') { sh 'npm test' }
stage('Build') { sh 'npm run build' }
stage('Deploy') { sh 'pm2 restart app' }
```

## Spring Boot Pipeline Structure
```groovy
stage('Build') { sh 'mvn clean package' }
stage('Test') { sh 'mvn test' }
stage('Package') { sh 'mvn package' }
stage('Deploy') { sh 'systemctl restart app' }
```

**Interview Question:** *"What are the key differences between Node.js and Spring Boot pipelines?"*

**Answer:**
> "Main differences:
> 
> **Build Tool**:
> - Node.js: npm/yarn (package manager)
> - Spring Boot: Maven/Gradle (build automation)
> 
> **Output**:
> - Node.js: Built static files or bundled JS
> - Spring Boot: Executable JAR/WAR file
> 
> **Testing**:
> - Node.js: Jest, Mocha (JavaScript)
> - Spring Boot: JUnit, Mockito (Java)
> 
> **Deployment**:
> - Node.js: PM2, Forever (process managers)
> - Spring Boot: systemd, Docker, embedded Tomcat
> 
> **Dependencies**:
> - Node.js: node_modules (can be huge)
> - Spring Boot: Packaged in JAR (self-contained)
> 
> Both can use Docker, Kubernetes, and similar deployment strategies."

---

# 🎯 Common Jenkins Interview Questions

## Q1: What is the difference between Declarative and Scripted Pipeline?

**Answer:**
> "There are two types of Jenkins pipelines:
> 
> **Declarative Pipeline** (Recommended):
> - More structured and easier to read
> - Uses `pipeline { }` block
> - Better syntax validation
> - Similar to YAML-based CI/CD
> 
> **Scripted Pipeline**:
> - More flexible, uses Groovy directly
> - Uses `node { }` block
> - Complete programming control
> - Harder to maintain
> 
> For most cases, Declarative is better unless you need complex conditional logic."

## Q2: How do you handle secrets in Jenkins?

**Answer:**
> "Jenkins provides several ways:
> 
> 1. **Jenkins Credentials**: Store in Jenkins UI
> 2. **withCredentials**: Inject as environment variables
> 3. **Credential Binding Plugin**: Masks secrets in logs
> 4. **External Tools**: HashiCorp Vault, AWS Secrets Manager
> 
> Example:
> ```groovy
> withCredentials([string(credentialsId: 'db-password', variable: 'DB_PASS')]) {
>   sh 'java -jar app.jar --spring.datasource.password=$DB_PASS'
> }
> ```"

## Q3: How do you optimize Jenkins pipeline execution time?

**Answer:**
> "Several strategies:
> 
> 1. **Parallel Stages**: Run independent tasks simultaneously
> 2. **Caching**: Use Maven cache, Docker layer caching
> 3. **Agents**: Distribute work across multiple agents
> 4. **Skip Stages**: Use `when` conditions
> 5. **Incremental Builds**: Build only changed modules
> 
> Example: Running unit tests and security scans in parallel can reduce build time by 40-60%."

## Q4: How do you rollback a failed deployment?

**Answer:**
> "Multiple approaches:
> 
> **Docker**:
> ```bash
> docker run -d myapp:previous-build-number
> ```
> 
> **Kubernetes**:
> ```bash
> kubectl rollout undo deployment/myapp
> ```
> 
> **JAR/Systemd**:
> ```bash
> cp /backup/app-v1.jar /opt/apps/app.jar
> systemctl restart myapp
> ```
> 
> We also keep Jenkins build artifacts so we can redeploy any previous successful build."

## Q5: What Jenkins plugins have you used?

**Answer:**
> "Common plugins I've used:
> 
> **For Node.js**:
> - NodeJS Plugin: Manage Node versions
> - Docker Pipeline: Docker commands
> - Slack Notification: Build alerts
> 
> **For Spring Boot**:
> - Maven Integration: Build Java projects
> - JUnit Plugin: Test reports
> - SonarQube Scanner: Code quality
> - Kubernetes Plugin: K8s deployments
> 
> **Common**:
> - Git Plugin: SCM integration
> - Blue Ocean: Modern UI
> - Credentials Plugin: Secret management"

---

## ✅ Quick Summary

✅ Jenkins supports both Node.js and Spring Boot applications  
✅ Node.js uses npm/yarn; Spring Boot uses Maven/Gradle  
✅ Node.js produces built files; Spring Boot creates JAR files  
✅ Both can use Docker, Kubernetes for deployment  
✅ Jenkins provides 3000+ plugins for any tech stack  
✅ Self-hosted giving complete control  
✅ Industry standard for enterprise CI/CD  

---

## 📚 Interview Preparation Checklist

### General Jenkins
- [ ] Declarative vs Scripted pipeline
- [ ] Basic Jenkinsfile structure
- [ ] Webhook triggers
- [ ] Secret management
- [ ] Parallel stages
- [ ] Jenkins agents

### Node.js Specific
- [ ] npm ci vs npm install
- [ ] PM2 deployment
- [ ] Docker for Node.js
- [ ] Environment variables

### Spring Boot Specific
- [ ] Maven lifecycle (clean, package, install)
- [ ] JUnit test reports
- [ ] JAR deployment
- [ ] Spring Profiles
- [ ] systemd service management
- [ ] SonarQube integration

### DevOps
- [ ] Docker build and push
- [ ] Kubernetes deployment
- [ ] Multi-environment setup
- [ ] Rollback strategies
