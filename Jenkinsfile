pipeline {
    agent any
    environment {
        DOCKER_REGISTRY = "docker.io/yourusername"
        IMAGE_NAME = "nodejs-ci-cd-demo"
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/yourusername/nodejs-ci-cd-demo.git'
            }
        }
        stage('Build') {
            steps {
                sh 'npm install'
            }
        }
        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
        stage('Docker Build') {
            steps {
                sh "docker build -t $DOCKER_REGISTRY/$IMAGE_NAME:${BUILD_NUMBER} ."
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh "echo $PASS | docker login -u $USER --password-stdin"
                    sh "docker push $DOCKER_REGISTRY/$IMAGE_NAME:${BUILD_NUMBER}"
                }
            }
        }
        stage('Deploy') {
            steps {
                sh """
                docker pull $DOCKER_REGISTRY/$IMAGE_NAME:${BUILD_NUMBER}
                docker stop nodejs-ci-cd-demo || true
                docker rm nodejs-ci-cd-demo || true
                docker run -d --name nodejs-ci-cd-demo -p 3000:3000 $DOCKER_REGISTRY/$IMAGE_NAME:${BUILD_NUMBER}
                """
            }
        }
    }
    post {
        failure {
            echo "Pipeline failed. Sending alert..."
        }
        success {
            echo "Deployment successful!"
        }
    }
}
