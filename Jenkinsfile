pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }

        stage('Verify') {
            steps {
                echo 'Verifying project files'
                sh 'ls -la'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying website to Nginx'
                sh 'cp index.html /usr/share/nginx/html/index.html'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'curl -f http://localhost'
                echo 'Website deployment successful!'
            }
        }
    }
}