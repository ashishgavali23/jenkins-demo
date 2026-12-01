pipeline {
    agent any
    environment {
        APP_NAME = 'demo-app'
        DEPLOY = 'yes'
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                bat 'dir'
            }
        }
        stage('Build') {
            steps {
                bat 'echo Building %APP_NAME%, build number %BUILD_NUMBER%'
                bat 'type version.txt'
            }
        }
        stage('Test') {
            steps {
                bat 'if not exist version.txt exit /b 1'
            }
        }
        stage('Deploy') {
            when {
                environment name: 'DEPLOY', value: 'yes'
            }
            steps {
                echo 'Deploying the app'
            }
        }
    }
    post {
        always {
            echo 'Pipeline finished'
        }
        success {
            echo 'Pipeline passed'
        }
        failure {
            echo 'Build failed - check the console log'
        }
    }
}