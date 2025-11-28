pipeline {
    agent any
    tools {
        maven 'maven'
    }

    environment {
        APP_IMAGE = "sky_redis_app"
        DOCKER_COMPOSE = "docker-compose.yml"
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'YOUR_GIT_REPO_URL'
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh "docker build -t ${APP_IMAGE}:latest ."
                }
            }
        }

        stage('Stop Existing Containers') {
            steps {
                script {
                    // Stop running containers if present
                    sh '''
                    docker ps -q --filter "name=sak_app" | grep -q . && docker stop sak_app || true
                    docker ps -q --filter "name=sak_redis" | grep -q . && docker stop sak_redis || true
                    '''
                }
            }
        }

        stage('Start Using Docker Compose') {
            steps {
                sh "docker-compose -f ${DOCKER_COMPOSE} up -d --build"
            }
        }

        // Optional: Push App image to DockerHub
        // Uncomment if needed
        /*
        stage('Push to DockerHub') {
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-credentials') {
                        sh "docker tag ${APP_IMAGE}:latest YOUR_DOCKERHUB_USERNAME/${APP_IMAGE}:latest"
                        sh "docker push YOUR_DOCKERHUB_USERNAME/${APP_IMAGE}:latest"
                    }
                }
            }
        }
        */
    }

    post {
        always {
            echo "Pipeline completed!"
        }
    }
}
