pipeline {
    agent {
        docker {
            image 'sbx/playwright:latest'
            args '-u root --entrypoint='
        }
    }

    stages {
        stage('verifier dependeance'){
            steps{
                sh "playwright --version"
            }
        }
        stage('installe les dependances'){
            steps{
                sh "npm install"
            }
        }
        stage('lancer le test'){
            steps{
                sh "npx playwright test"
            }
        }
    }
}
