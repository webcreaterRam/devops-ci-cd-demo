pipeline {
    agent any

    tools {
        nodejs "NodeJS"   // yeh wahi name hai jo tumne Global Tool Configuration mein diya hai
    }

    stages {
        stage ('Checkout') {
            steps {
                // Pull code from github repository
                git branch: 'main', url: 'https://github.com/webcreaterRam/devops-ci-cd-demo.git'
            }
        }

        stage ('Build') {
            steps {
                // To install Node.js dependencies
                sh 'npm install'
            }
        }

        stage ('Test') {
            steps {
                // To run tests
                sh 'node index.js & sleep 5'
            }
        }
    }
}