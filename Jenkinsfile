pipeline {
    agent any

    environment {
        AWS_REGION     = 'ap-south-1'
        ECR_REGISTRY   = '527781200896.dkr.ecr.ap-south-1.amazonaws.com'
        ECR_REPOSITORY = 'thunderbird350-app'

        EKS_CLUSTER    = 'thunderbird350-eks'
        K8S_NAMESPACE  = 'thunderbird350'
        K8S_DEPLOYMENT = 'thunderbird350-app'
        K8S_CONTAINER  = 'nginx-app'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Environment') {
            steps {
                sh '''
                    echo "Checking AWS identity..."
                    aws sts get-caller-identity

                    echo "Checking Docker..."
                    docker --version

                    echo "Checking kubectl..."
                    kubectl version --client
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t ${ECR_REGISTRY}/${ECR_REPOSITORY}:${BUILD_NUMBER} \
                    -t ${ECR_REGISTRY}/${ECR_REPOSITORY}:latest .
                '''
            }
        }

        stage('Login to AWS ECR') {
            steps {
                sh '''
                    aws ecr get-login-password --region ${AWS_REGION} | \
                    docker login --username AWS --password-stdin ${ECR_REGISTRY}
                '''
            }
        }

        stage('Push Image to ECR') {
            steps {
                sh '''
                    docker push ${ECR_REGISTRY}/${ECR_REPOSITORY}:${BUILD_NUMBER}
                    docker push ${ECR_REGISTRY}/${ECR_REPOSITORY}:latest
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    echo "Updating EKS kubeconfig..."

                    aws eks update-kubeconfig \
                    --region ${AWS_REGION} \
                    --name ${EKS_CLUSTER}

                    echo "Updating Kubernetes deployment..."

                    kubectl set image deployment/${K8S_DEPLOYMENT} \
                    ${K8S_CONTAINER}=${ECR_REGISTRY}/${ECR_REPOSITORY}:${BUILD_NUMBER} \
                    -n ${K8S_NAMESPACE}

                    echo "Waiting for rollout..."

                    kubectl rollout status deployment/${K8S_DEPLOYMENT} \
                    -n ${K8S_NAMESPACE} \
                    --timeout=180s

                    echo "Deployment successful!"
                '''
            }
        }
    }

    post {
        success {
            echo 'Thunderbird 350 CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'Thunderbird 350 CI/CD Pipeline failed!'
        }
    }
}
