
pipeline {
    agent any

     triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Getting source code from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building application from git...'
            }
        }

        stage('Test') {
            steps {
                echo 'Running automated tests from git...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application from git....'
            }
        }
    }
}
