pipeline {
    agent any

    tools {
        jdk 'JDK-21'
        maven 'Maven-3.10'
    }

    stages {
        stage('Build and Test') {
            steps {
                dir('Calculator_new') {
                    bat 'mvn clean verify'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                dir('Calculator_new') {
                    withSonarQubeEnv('SonarQube-Local') {
                        bat 'mvn sonar:sonar -Dsonar.projectKey=sqa_7cf2d77faad818190de16a0c003c4af49893cdcc'
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Build, tests, and SonarQube analysis succeeded.'
            slackSend(channel: '#jenkins-notifications', message: "SUCCESS: ${env.JOB_NAME} build #${env.BUILD_NUMBER}")
        }
        failure {
            echo 'Pipeline failed. Check the Console Output.'
            slackSend(channel: '#jenkins-notifications', message: "FAILURE: ${env.JOB_NAME} build #${env.BUILD_NUMBER}")
        }
    }
}
