pipeline {
    agent any

    tools {
        nodejs "Node20"
    }

    stages {
        stage('Instalar dependencias') {
            steps {
                sh 'rm -rf node_modules package-lock.json'
                sh 'npm install'
            }
        }

        stage('Ejecutar tests') {
            steps {
                sh 'npm test'
            }
        }
    }
}