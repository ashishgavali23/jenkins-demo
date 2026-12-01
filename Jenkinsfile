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
                sh 'ls'
            }
        }
        stage('Build') {
            steps {
                sh 'echo "Building ${APP_NAME}, build number ${BUILD_NUMBER}"'
                sh 'cat version.txt'
            }  
        }
        stage('Test') {
            steps {
                sh 'test -f version.txt'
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