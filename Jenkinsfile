pipeline {
    agent any // Specifies that the pipeline can run on any available agent

    stages {
        stage('Checkout') {
            steps {
                // Checkout code from your SCM (e.g., Git)
                git 'https://github.com/your-org/your-repo.git' 
            }
        }

        stage('Build') {
            steps {
                // Example build command (replace with your actual build command)
                sh 'mvn clean install' 
            }
        }

        stage('Test') {
            steps {
                // Example test command (replace with your actual test command)
                sh 'mvn test' 
            }
        }
    }

    post { 
        // Actions to perform after the pipeline completes
        always {
            echo 'Pipeline finished.'
        }
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
