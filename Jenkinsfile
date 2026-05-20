pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building application...'
                "C:\Users\deepa\AppData\Local\Programs\Python\Python310\python.exe" app.py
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
