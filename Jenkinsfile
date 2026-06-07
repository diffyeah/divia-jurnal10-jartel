pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                sh './run.sh'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing berhasil'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy berhasil'
            }
        }
    }
}