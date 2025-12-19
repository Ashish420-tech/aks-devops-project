pipeline {
    agent any

    environment {
        ACR_NAME   = "ashishdevopsacr"
        ACR_LOGIN  = "ashishdevopsacr.azurecr.io"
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

        stage('Tag Image') {
            steps {
                sh '''
                  docker tag $IMAGE_NAME:$IMAGE_TAG \
                  $ACR_LOGIN/$IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Login to ACR') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'acr-creds',
                    usernameVariable: 'ACR_USER',
                    passwordVariable: 'ACR_PASS'
                )]) {
                    sh 'docker login $ACR_LOGIN -u $ACR_USER -p $ACR_PASS'
                }
            }
        }

        stage('Push to ACR') {
            steps {
                sh 'docker push $ACR_LOGIN/$IMAGE_NAME:$IMAGE_TAG'
            }
        }
    }

    post {
        always {
            sh 'docker logout $ACR_LOGIN || true'
            sh 'docker image prune -f'
        }
    }
}

