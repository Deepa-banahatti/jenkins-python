pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building application...'
                bat 'python app.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                bat 'python test_app.py'
            }
        }
    }

    post {
        success {
            echo 'BUILD AND TEST SUCCESSFUL'
        }
        failure {
            echo 'BUILD FAILED'
        }
    }
}
