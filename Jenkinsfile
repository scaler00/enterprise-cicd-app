pipeline {
    agent { label 'docker-agent' }

    environment {
        DOCKER_CREDS_ID = 'dockerhub-creds'
        DOCKER_REGISTRY = 'docker.io'
        DOCKER_IMAGE_NAME = "yourdockerhubusername/enterprise-app"
        IMAGE_TAG = "v1.0.${BUILD_NUMBER}"
        FULL_IMAGE = "${DOCKER_IMAGE_NAME}:${IMAGE_TAG}"
        PROD_SERVER_IP = "10.0.1.50"
        PROD_USER = "deploy_user"
    }

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Install & Test') {
            steps {
                sh 'npm ci'
                sh 'npm test'
            }
        }

        stage('Build Docker') {
            steps {
                sh "docker build -t ${FULL_IMAGE} ."
            }
        }

        stage('Push Docker') {
            steps {
                echo "Push step placeholder"
            }
        }
    }
}
