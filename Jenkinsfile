pipeline {
    agent any

    tools {
        maven 'Maven3'   // must match the Maven tool name in Jenkins
        jdk 'jdk11'      // must match the JDK tool name in Jenkins
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/<your-username>/maven-demo.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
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

        stage('Deploy') {
            steps {
                echo 'Deploying artifact...'
                sh 'mkdir -p /tmp/deploy && cp target/*.jar /tmp/deploy/'
            }
        }
    }

    post {
        success {
            echo '✅ Build and Deploy successful!'
        }
        failure {
            echo '❌ Build failed!'
        }
    }
}
