
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "preethamlmd/secondia"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Test') {
            steps {
                echo 'Building Maven project and running tests'
                bat 'mvn clean package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Running SonarQube analysis'

                withSonarQubeEnv('SonarQube') {
                    bat 'mvn sonar:sonar -Dsonar.projectKey=SecondIA -Dsonar.projectName=SecondIA'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'

                bat 'docker build -t %DOCKER_IMAGE%:%IMAGE_TAG% .'

                bat 'docker tag %DOCKER_IMAGE%:%IMAGE_TAG% %DOCKER_IMAGE%:latest'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    bat '''
                        @echo off

                        echo Logging in to Docker Hub...

                        echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin

                        if errorlevel 1 exit /b 1

                        echo Pushing versioned image...

                        docker push %DOCKER_IMAGE%:%IMAGE_TAG%

                        if errorlevel 1 exit /b 1

                        echo Pushing latest image...

                        docker push %DOCKER_IMAGE%:latest

                        if errorlevel 1 exit /b 1

                        echo Docker Hub push completed successfully.

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Maven, SonarQube, Docker Build and Docker Hub Push completed!'
        }

        failure {
            echo 'FAILED: Check the Console Output for the error.'
        }

        always {
            bat '''
                @echo off
                docker rmi %DOCKER_IMAGE%:%IMAGE_TAG% %DOCKER_IMAGE%:latest >NUL 2>&1
                exit /b 0
            '''
        }
    }
}
