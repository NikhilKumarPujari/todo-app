pipeline {
    agent any  // Changed from 'docker-slave' to 'any' to run on master
    
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', 
                url: 'https://github.com/NikhilKumarPujari/todo-app.git'
            }
        }
        
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t todo-app .'
            }
        }
        
        stage('Run Container') {
            steps {
                sh '''
                docker stop todo-app || true
                docker rm todo-app || true
                docker run -d -p 5000:5000 --name todo-app todo-app
                '''
            }
        }
    }
    
    post {
        always {
            echo 'Cleaning up workspace'
            deleteDir()
        }
    }
}
