pipeline {
    agent any

    environment {
        DOCKER_REGISTRY = "devaseesh/microservices"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/DevaseeshKumar/Microservices.git'
            }
        }

        stage('Build Admin Service') {
            steps {
                dir('AdminService') {
                    sh 'mvn clean package -DskipTests'
                    sh 'docker build -t adminservice:latest .'
                }
            }
        }

        stage('Build Faculty Service') {
            steps {
                dir('FacultyService') {
                    sh 'mvn clean package -DskipTests'
                    sh 'docker build -t facultyservice:latest .'
                }
            }
        }

        stage('Build Student Service') {
            steps {
                dir('StudentService') {
                    sh 'mvn clean package -DskipTests'
                    sh 'docker build -t studentservice:latest .'
                }
            }
        }

        stage('Build Eureka Server') {
            steps {
                dir('EurekaServer') {
                    sh 'mvn clean package -DskipTests'
                    sh 'docker build -t eurekaserver:latest .'
                }
            }
        }

        stage('Run Docker Compose') {
            steps {
                sh 'docker-compose down'
                sh 'docker-compose up -d --build'
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully!"
        }
        failure {
            echo "Pipeline failed!"
        }
    }
}
