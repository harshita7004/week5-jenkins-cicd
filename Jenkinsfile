pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checkout successful'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
                bat 'dir'
            }
        }

        stage('Test') {
            steps {
                bat 'if exist app\\index.html (echo Test Passed) else (exit /b 1)'
            }
        }

        stage('Validation') {
            steps {
                bat 'findstr /C:"Jenkins CI/CD Practical" app\\index.html'
            }
        }
    }
}
