wqpipeline {
    agent any


    stages {
        stage('Checkout') {
            steps {
               checkout scm
            }
        }

        stage('Login to ECR') {
            steps {
                sh '''
                aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 835090871711.dkr.ecr.us-east-1.amazonaws.com
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-ecr-demo .'
            }
        }

        stage('Tag Docker Image') {
            steps {
                sh 'docker tag jenkins-ecr-demo:latest 835090871711.dkr.ecr.us-east-1.amazonaws.com/jenkins-ecr-demo:latest'
            }
        }

        stage('Push to ECR') {
            steps {
                sh 'docker push 835090871711.dkr.ecr.us-east-1.amazonaws.com/jenkins-ecr-demo:latest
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
