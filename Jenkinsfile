pipeline {
    agent any

    environment {
        IMAGE_NAME = 'sample-app'
        IMAGE_TAG  = "${env.BUILD_NUMBER}"
    }

    options {
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Lint') {
            steps {
                sh 'python3 -m pip install --quiet flake8 pytest'
                sh 'python3 -m flake8 app.py || true'
            }
        }
        stage('Test') {
            steps {
                sh 'python3 -m pytest -q --junitxml=test-results.xml'
            }
            post {
                always { junit allowEmptyResults: true, testResults: 'test-results.xml' }
            }
        }
        stage('Docker Build') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }
        stage('Deploy (example)') {
            when { branch 'main' }
            steps {
                input message: 'Deploy to staging?', ok: 'Deploy'
                echo "Example deploy step: push ${IMAGE_NAME}:${IMAGE_TAG} to your registry and update your service."
                // sh "docker push <your-registry>/${IMAGE_NAME}:${IMAGE_TAG}"
            }
        }
    }

    post {
        success { echo 'Pipeline succeeded.' }
        failure { echo 'Pipeline failed — check stage logs.' }
    }
}
