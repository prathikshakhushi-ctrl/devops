pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo 'Compiling java application'
                bat 'javac App.java AppTest.java'
            }
        }
        stage('Test') {
            steps {
                echo 'Executing automated tests'
                bat 'java -cp . AppTest'
            }
        }
        stage('run appliaction'){
            steps{
                echo 'running java application'
                bat 'java -cp . App'
            }
        }
    }
    post {
        success {
            echo 'CI pipeline executed successfully'
        }
        failure {
            echo 'CI pipeline failed'
        }
    }
}
