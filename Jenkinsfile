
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
    }
}
