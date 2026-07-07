pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/landarouche/gestion-stock.git'
            }
        }

        stage('Build Backend') {
            steps {
                dir('backend-springboot') {
                    bat 'mvn clean install -DskipTests'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    dir('backend-springboot') {
                        bat 'mvn sonar:sonar -Dsonar.projectKey=warehouse -Dsonar.projectName=warehouse -Dsonar.branch.name=master'
                    }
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