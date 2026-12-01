pipeline {
    agent any
        environment {
        IMAGE = 'demo-app'
        DEPLOY = 'yes'
        PATH = "C:\\Program Files\\Docker\\Docker\\resources\\bin;${env.PATH}"
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                bat 'dir'
            }
        }
        stage('Docker check') {
            steps {
                bat 'docker version'
            }
        }
        stage('Build image') {
            steps {
                bat 'docker build -t %IMAGE%:%BUILD_NUMBER% .'
                bat 'docker images %IMAGE%'
            }
        }
        stage('Deploy') {
            when {
                environment name: 'DEPLOY', value: 'yes'
            }
            steps {
                bat 'docker rm -f demo-web'
                bat 'docker run -d --name demo-web -p 8087:80 %IMAGE%:%BUILD_NUMBER%'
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