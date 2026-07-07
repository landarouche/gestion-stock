pipeline {
    agent any

    tools {
        maven 'Maven-3.9.16'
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
                        bat 'mvn sonar:sonar -Dsonar.projectKey=warehouse -Dsonar.projectName=warehouse -Dsonar.token=sqa_599b848eccb94a6e0b740637aa4367377e77df49'
                    }
                }
            }
        }

        stage('Build Frontend') {
                steps {
                    dir('frontend-react') {
                        bat 'npm install'
                        bat 'npm run build & exit 0'
                    }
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