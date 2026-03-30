pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t mr.paraselli/springboot-azure-cicd .'
            }
        }
        stage('Push Image') {
            steps {
                sh 'docker push mr.paraselli/springboot-azure-cicd'
            }
        }
        stage('Deploy') {
            steps {
                sh 'kubectl apply -f k8s/'
            }
        }
    }
}