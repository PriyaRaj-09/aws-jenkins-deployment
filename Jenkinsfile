pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }

        stage('Verify') {
            steps {
                echo 'AWS Jenkins Deployment Project'
                sh 'ls -la'
            }
        }

        stage('Complete') {
            steps {
                echo 'Pipeline completed successfully!'
            }
        }
    }
}