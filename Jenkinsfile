pipeline {
    agent any

    stages {

        stage('Clone Repo') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'github-pat',
                                                  usernameVariable: 'USER',
                                                  passwordVariable: 'TOKEN')]) {
                    sh 'git clone https://$USER:$TOKEN@github.com/sujiths-way/project.git'
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build React App') {
            steps {
                sh 'npm run build'
            }
        }
    }
}
