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
        stage('SonarQube Analysis') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=projet-devops -Dsonar.projectName=projet-devops'
                    }
                }
            }
        }
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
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
