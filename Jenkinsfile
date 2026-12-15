pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Starting Thunderbird 350 CI Pipeline'
                checkout scm
            }
        }

        stage('Git Verification') {
            steps {
                sh 'git --version'
            }
        }

        stage('Java Verification') {
            steps {
                sh 'java -version'
            }
        }

        stage('Docker Verification') {
            steps {
                sh 'docker --version'
                sh 'docker ps'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t thunderbird350-app:${BUILD_NUMBER} .'
            }
        }

        stage('Build Success') {
            steps {
                echo 'Thunderbird 350 Docker Image Built Successfully!'
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL!'
        }

        failure {
            echo 'BUILD FAILED!'
        }
    }
}
