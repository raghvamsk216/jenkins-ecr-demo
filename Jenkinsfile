pipeline {
    agent any

    environment {
        AWS_REGION = 'us-east-1'
        AWS_ACCOUNT = '835090871711'
        ECR_REPO = 'jenkins-ecr-demo'
        IMAGE_TAG = 'latest'
        ECR_URI = "${AWS_ACCOUNT}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPO}:${IMAGE_TAG}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Login to ECR') {
            steps {
                sh '''
                aws ecr get-login-password --region $AWS_REGION \
                  | docker login --username AWS --password-stdin ${AWS_ACCOUNT}.dkr.ecr.${AWS_REGION}.amazonaws.com
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $ECR_REPO:$IMAGE_TAG .'
            }
        }

        stage('Tag Docker Image') {
            steps {
                sh 'docker tag $ECR_REPO:$IMAGE_TAG $ECR_URI'
            }
        }

        stage('Push to ECR') {
            steps {
                sh 'docker push $ECR_URI'
            }
        }
    }

    post {
        success {
            echo "Image pushed successfully: $ECR_URI"
        }
        failure {
            echo "Pipeline failed!"
        }
    }
}
