
pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                echo 'Repository cloned successfully!'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '"C:\\Users\\amirt\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t hkiriikhalil/my-app:latest .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                bat '"C:\\Users\\amirt\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" images'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    bat '''
                    @echo off
                    echo %DOCKERHUB_TOKEN% | "C:\\Users\\amirt\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" login --username "%DOCKERHUB_USERNAME%" --password-stdin

                    "C:\\Users\\amirt\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push hkiriikhalil/my-app:latest

                    "C:\\Users\\amirt\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" logout
                    '''
                }
            }
        }
    }
}
