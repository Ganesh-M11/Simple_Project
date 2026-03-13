pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/YOUR_USERNAME/springboot-demo.git'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t springboot-demo .'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker run -d -p 8081:8080 springboot-demo'
            }
        }

    }
}