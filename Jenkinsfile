pipeline {
    agent any

    tools {
        nodejs 'NodeJS'  // Replace with your configured NodeJS name
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Newman and Reporters') {
            steps {
                bat '''
                npm install -g newman
                npm install -g newman-reporter-htmlextra
                npm install -g newman-reporter-junitfull
                '''
            }
        }

        stage('Run Newman Tests') {
            steps {
                bat '''
                if not exist reporter mkdir reporter
                npx newman run API.json -r cli,htmlextra,junitfull --reporter-htmlextra-export reporter\\report.html --reporter-junitfull-export reporter\\report.xml --insecure
                '''
            }
        }

        stage('Archive Reports') {
            steps {
                archiveArtifacts artifacts: 'reporter/*', fingerprint: true
            }
        }
    }
}
