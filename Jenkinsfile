pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/alyonastolyarenko-qa/api-tests-jenkins-newman.git'
            }
        }
        stage('Check Newman') {
            steps {
                sh 'newman --version'
            }
        }
        stage('Run API Tests') {
            steps {
                sh 'newman run collection.json -e environment.json'
            }
        }
    }
}