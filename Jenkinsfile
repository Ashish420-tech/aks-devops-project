pipeline {
    agent any

    environment {
        IMAGE_NAME = "aks-devops-app"
        IMAGE_TAG  = "v1"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
            }
        }

        stage('Run Container Test') {
            steps {
                sh '''
                  docker run -d -p 5001:5000 --name test-container $IMAGE_NAME:$IMAGE_TAG
                  sleep 5
                  curl http://localhost:5001/health
                  docker rm -f test-container
                '''
            }
        }
    }

    post {
        always {
            sh 'docker container prune -f'
        }
    }
}
