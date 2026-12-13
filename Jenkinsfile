pipeline{
    agent any
    environment{
        registry="localhost:5000"
        image_name="abh-app"
    }
    stages{
        stage('1. checkout code'){
            steps{
            checkout scm
            }
        }
        stage('2. application build and test'){
            steps{
                bat '"C:\\Users\\shash\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" app.py'
            }
        }
        stage('3. build and tag image'){
            steps{
                bat "docker build -t ${registry}/${image_name}:${BUILD_NUMBER} ."
            }
        }
        stage('4. push image to registery'){
            steps{
                bat "docker push ${registry}/${image_name}:${BUILD_NUMBER}"
            }
        }
    }
    post{
        success{
            echo "pipeline succeeded! image ${registry}/${image_name}:${BUILD_NUMBER} pushed"
        }
    }
}