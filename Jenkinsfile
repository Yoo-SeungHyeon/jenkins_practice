pipeline {
    agent { docker { image 'python:3.15.3-alpine3.25' } }
    stages {
        stage('build') {
            steps {
                sh 'python --version'
            }
        }
    }
}