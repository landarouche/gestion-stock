pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/landarouche/gestion-de-stock.git'
            }
        }

        stage('Build Backend') {
            steps {
                dir('backend-springboot') {
                    bat 'mvn clean install -DskipTests'
                }
            }
        }

        stage('Build Frontend') {
            steps {
                dir('frontend-react') {
                    bat 'npm install'
                    bat 'npm run build'
                }
            }
        }

    }

    post {
        success {
            echo 'Pipeline terminé avec succès !'
        }
        failure {
            echo 'Pipeline échoué !'
        }
    }
}