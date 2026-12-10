pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
        PYTHON = "C:\Users\student\AppData\Local\Microsoft\WindowsApps\python.exe"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                echo "Checking out source code from GitHub..."
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo "Checking Python installation..."

                bat '''
                    "%PYTHON%" --version
                    "%PYTHON%" -m pip --version
                '''

                echo "Installing Python dependencies..."

                bat '''
                    if exist requirements.txt (
                        "%PYTHON%" -m pip install -r requirements.txt
                    ) else (
                        echo No requirements.txt found. Skipping dependency installation.
                    )
                '''

                echo "Running application tests..."

                bat '''
                    if exist test_app.py (
                        "%PYTHON%" test_app.py
                    ) else (
                        echo No test_app.py found. Skipping tests.
                    )
                '''
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo "Building Docker image..."

                bat """
                    docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} .
                """

                bat """
                    docker tag ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ${REGISTRY}/${IMAGE_NAME}:latest
                """
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo "Pushing Docker image to local registry..."

                bat """
                    docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}
                """

                bat """
                    docker push ${REGISTRY}/${IMAGE_NAME}:latest
                """
            }
        }
    }

    post {
        success {
            echo "======================================"
            echo "PIPELINE EXECUTED SUCCESSFULLY!"
            echo "Docker Image: ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
            echo "Latest Image: ${REGISTRY}/${IMAGE_NAME}:latest"
            echo "======================================"
        }

        failure {
            echo "PIPELINE FAILED! Check Jenkins Console Output."
        }

        always {
            echo "Jenkins Pipeline Execution Completed."
        }
    }
}
