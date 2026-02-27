pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Pulling code from GitHub...'
            }
        }
        stage('Build') {
            steps {
                echo 'Building Java Application...'
                // This replaces your old test.txt logic
                sh 'echo "Build version 1.0.0 successful" > build.log'
            }
        }
        stage('Test') {
            steps {
                echo 'Running Unit Tests...'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying to Staging Environment...'
            }
        }
    }
}
