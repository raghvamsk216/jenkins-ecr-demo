wqpipeline {
    agent any

    environment {
        AWS_REGION   = 'ap-south-1'                  // your AWS region
        AWS_ACCOUNT  = credentials('aws-account-id') // Jenkins credential for AWS account ID
        ECR_REPO     = 'my-ecr-repo'                 // your ECR repository name
        IMAGE_TAG    = 'latest'                      // image tag
        ECR_URI      = "${AWS_ACCOUNT}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPO}:${IMAGE_TAG}"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/your-username/your-repo.git'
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
