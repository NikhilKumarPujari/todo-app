pipeline {
    agent {
        label 'docker-slave'
    }
    
    environment {
        DOCKER_IMAGE = 'todo-app'
        DOCKER_TAG = "build-${BUILD_NUMBER}"
    }
    
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/your-username/todo-app.git'
            }
        }
        
        stage('Build') {
            steps {
                sh 'docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} .'
            }
        }
        
        stage('Unit Test') {
            steps {
                sh 'python -m pytest tests/unit/ --junitxml=unit-test-results.xml'
            }
            post {
                always {
                    junit 'unit-test-results.xml'
                }
            }
        }
        
        stage('Integration Test') {
            steps {
                sh 'python -m pytest tests/integration/ --junitxml=integration-test-results.xml'
            }
            post {
                always {
                    junit 'integration-test-results.xml'
                }
            }
        }
        
        stage('Deploy') {
            steps {
                script {
                    // Stop and remove any existing container
                    sh 'docker stop todo-app || true'
                    sh 'docker rm todo-app || true'
                    
                    // Run new container
                    sh 'docker run -d --name todo-app -p 5000:5000 ${DOCKER_IMAGE}:${DOCKER_TAG}'
                }
            }
        }
    }
    
    post {
        always {
            // Archive artifacts if needed
            archiveArtifacts artifacts: '**/target/*.jar', fingerprint: true
            
            // Publish HTML reports
            publishHTML target: [
                allowMissing: false,
                alwaysLinkToLastBuild: false,
                keepAll: true,
                reportDir: 'reports',
                reportFiles: 'index.html',
                reportName: 'HTML Report'
            ]
        }
    }
}
