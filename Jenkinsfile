pipeline {
    agent { label 'slave_node' }
    tools {
        maven 'maven3.9'
    }
    stages {
        stage('Checkout the code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Narasimha88-bot/Docker_Repo.git'
            }
        }
        stage('Package the build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }
       stage('Build Docker Image') {
    steps {
        sh 'docker build -t my-repo .'
         }
    }
        
        stage('Push and pull the image to the ECR and run the Container') {
            steps {
                sh '''

                # Stop and remove old container if exists
                docker rm -f my-app-container || true

                # Tag image with ECR repo path
                docker tag my-repo:latest 183004894778.dkr.ecr.us-east-1.amazonaws.com/narasimha/sample-repo:latest

                # Push image to ECR
                docker push 183004894778.dkr.ecr.us-east-1.amazonaws.com/narasimha/sample-repo:latest

                # Pull image back from ECR
                docker pull 183004894778.dkr.ecr.us-east-1.amazonaws.com/narasimha/sample-repo:latest

                # Run new container
                docker run -d -p 8082:8080 --name my-tomcat-app-container3 \
                  183004894778.dkr.ecr.us-east-1.amazonaws.com/narasimha/sample-repo:latest
                '''
            }
        }
    }
}
