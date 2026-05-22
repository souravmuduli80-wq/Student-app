pipeline {

    agent any

    tools {

        maven 'Maven'
    }

    stages {

        stage('Clone') {

            steps {

                git 'https://github.com/souravmuduli80-wq/Student-app.git'
            }
        }

        stage('Build') {

            steps {

                sh 'mvn clean package'
            }
        }

        stage('Test') {

            steps {

                echo 'Testing Application'
            }
        }

        stage('Deploy') {

            steps {

                echo 'Deploying Application'
            }
        }
    }
}
