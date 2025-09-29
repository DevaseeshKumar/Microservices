pipeline {
    agent any

    environment {
        DOCKER_COMPOSE = 'docker-compose.yml'
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/DevaseeshKumar/Microservices.git'
            }
        }

        stage('Build Admin Service') {
            steps {
                dir('AdminService') {
                    bat 'mvn clean package -DskipTests'
                    bat 'docker build -t adminservice:latest .'
                }
            }
        }

        stage('Build Faculty Service') {
            steps {
                dir('FacultyService') {
                    bat 'mvn clean package -DskipTests'
                    bat 'docker build -t facultyservice:latest .'
                }
            }
        }

        stage('Build Student Service') {
            steps {
                dir('StudentService') {
                    bat 'mvn clean package -DskipTests'
                    bat 'docker build -t studentservice:latest .'
                }
            }
        }

        stage('Build Eureka Server') {
            steps {
                dir('EurekaServer') {
                    bat 'mvn clean package -DskipTests'
                    bat 'docker build -t eurekaserver:latest .'
                }
            }
        }

        stage('Run Docker Compose') {
            steps {
                bat 'docker-compose -f %DOCKER_COMPOSE% up -d --build'
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
