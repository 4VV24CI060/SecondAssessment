
pipeline {
    agent any

    tools {
        maven 'Maven-3.9.16'
    }

    stages {
        stage('SCM Synchronization') {
            steps {
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                bat 'mvn validate'
            }
        }

        stage('Compilation & Automated Testing') {
            steps {
                bat 'mvn clean package'
            }
        }
    }

    post {
        always {
            junit '**/target/surefire-reports/*.xml'
        }
        success {
            echo 'Build and tests completed successfully!'
        }
        failure {
            echo 'Build or tests failed!'
        }
    }
}
