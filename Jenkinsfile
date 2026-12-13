pipeline{
    agent any
    environment{
        registery:"localhost:5000"
        image_name:"abh-app"
    }
    stages{
        stage('1. checkout code'){
            steps{
            checkout scm
            }
        }
        stage('2. application build and test'){
            steps{
                bat 'C:\Users\shash\AppData\Local\Programs\Python\Python313\python.exe'
            }
        }
        stage('3. build and tag image'){
            steps{
                bat 'docker build -t localhost:5000/abh-app:1 .'
            }
        }
        stage('4. push image to registery'){
            steps{
                bat 'docker push localhost:5000/abh-app:1'
            }
        }
    }
    post{
        success{
            echo "pipeline succeeded! image localhost:5000/abh-app:1 pushed"
        }
    }
}