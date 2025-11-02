pipeline {
    agent any

    environment {
        APP_NAME = "jenkins-demo"
        DEPLOY_DIR = "/var/www/html/${APP_NAME}"
    }

    stages {

        stage('Checkout') {
            steps {
                echo "Cloning repository..."
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Building the project..."
                // Example: if using Node.js or Python, replace below with actual build commands
                sh '''
                echo "Simulating build process..."
                mkdir -p build
                echo "Build artifact generated at $(date)" > build/artifact.txt
                '''
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                // Example: replace with your real test commands
                sh '''
                echo "Running unit tests..."
                echo "All tests passed!" > test-report.txt
                '''
            }
            post {
                always {
                    junit 'test-results/*.xml' // only if you have test result XMLs
                }
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying application..."
                // Example: copy build artifact somewhere or run deployment script
                sh '''
                echo "Deploying build artifact..."
                mkdir -p ${DEPLOY_DIR}
                cp -r build/* ${DEPLOY_DIR}/
                echo "Deployment completed at $(date)" > ${DEPLOY_DIR}/deploy.log
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Build succeeded!"
        }
        failure {
            echo "❌ Build failed!"
        }
        always {
            echo "Pipeline finished at: ${new Date()}"
        }
    }
}

