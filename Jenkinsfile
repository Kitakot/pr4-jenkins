pipeline {
    agent any
    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }
    stages {
        stage('Checkout') {
            steps {
                deleteDir()
                checkout scm
                sh 'git rev-parse HEAD'
            }
        }
        stage('Build') {
            steps {
                sh 'sh build'
                archiveArtifacts artifacts: 'dist/release.txt', fingerprint: true
            }
        }
        stage('Test') {
            steps { sh 'sh test-release' }
        }
        stage('Deploy staging') {
            steps { sh 'sh deploy staging' }
        }
        stage('Smoke tests') {
            steps { sh 'sh smoke-tests staging' }
        }
        stage('Approval') {
            steps {
                timeout(time: 30, unit: 'MINUTES') {
                    input message: 'Promote this build to simulated prod?', ok: 'Deploy'
                }
            }
        }
        stage('Deploy prod') {
            steps {
                sh 'sh deploy prod'
                sh 'sh smoke-tests prod'
            }
        }
    }
    post {
        success { echo 'SIMULATION OK' }
        failure { echo 'SIMULATION FAILED' }
        aborted { echo 'SIMULATION ABORTED' }
        cleanup { deleteDir() }
    }
}
