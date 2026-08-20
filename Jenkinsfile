pipeline {
    agent any
 
    stages {
 
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }
 
        stage('Build') {
            steps {
                echo 'Building the application...'
                bat 'dir'
            }
        }
 
        stage('Test') {
            steps {
                echo 'Testing the application...'
                bat 'if exist index.html (echo index.html exists) else (exit /b 1)'
            }
        }
 
        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'
                bat 'docker build -t jenkins-docker-app .'
            }
        }
    }
}
