pipeline {
    agent any

    tools {
        jdk 'JDK-21'
        maven 'Maven-3.10'
    }

    stages {
        stage('Build and Test') {
            steps {
                bat 'mvn clean verify'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Local') {
                    bat 'mvn sonar:sonar -Dsonar.projectKey=sqa_9824afe66030c2094021b0f669eed14f64b235e5'
                }
            }
        }
    }

  post {
        success {
            echo 'Build, tests, and SonarQube analysis succeeded.'
            slackSend(channel: '#jenkins-notifications', color: 'good', message: "SUCCESS: ${env.JOB_NAME} build #${env.BUILD_NUMBER}", tokenCredentialId: 'slackKey', botUser: true)
        }
        failure {
            echo 'Pipeline failed. Check the Console Output.'
            slackSend(channel: '#jenkins-notifications', color: 'danger', message: "FAILURE: ${env.JOB_NAME} build #${env.BUILD_NUMBER}", tokenCredentialId: 'slackKey', botUser: true)
        }
    }
}
