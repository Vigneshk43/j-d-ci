pipeline {
    agent any

    environment {
        PATH = "C:\\Users\\HP\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;C:\\Users\\HP\\AppData\\Local\\Programs\\Python\\Python313;${env.PATH}"
    }

    stages {
        stage('Run App') {
            steps {
                bat 'python app.py'
            }
        }
        stage('Build Image') {
            steps {
                bat 'docker build -t localhost:5001/abh-app:1 .'
            }
        }
        stage('Push Image') {
            steps {
                bat 'docker push localhost:5001/abh-app:1'
            }
        }
    }
}
