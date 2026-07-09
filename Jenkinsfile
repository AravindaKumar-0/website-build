pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                echo 'Repository already checked out by Jenkins'
            }
        }

        stage('Build') {
            steps {
                sh '''
                mkdir -p build
                cp index.html build/
                echo "Build Completed"
                '''
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'build/**'
            }
        }
    }
}
