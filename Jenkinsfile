pipeline {
    agent any
    stages {
        stage('GIT') {
            steps { checkout scm }
        }
        stage('Clean') {
            steps { dir('backend') { sh 'mvn clean' } }
        }
        stage('Compile') {
            steps { dir('backend') { sh 'mvn compile' } }
        }
        stage('Tests') {
            steps { dir('backend') { sh 'mvn test' } }
        }
        stage('JAR') {
            steps { dir('backend') { sh 'mvn package -DskipTests' } }
        }
    }
    post {
        always {
            junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
        }
        success {
            archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
        }
    }
}