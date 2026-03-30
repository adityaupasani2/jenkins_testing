pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Code checked out from GitHub!'
                sh 'ls -la'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application...'
                sh 'echo Build done at $(date)'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'echo All tests passed!'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                sh 'echo Deployed successfully!'
            }
        }

    }

    post {
        success {
            echo 'Pipeline SUCCESS! Great job Aditya!'
        }
        failure {
            echo 'Pipeline FAILED! Check the logs!'
        }
    }
}
