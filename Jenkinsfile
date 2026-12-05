pipeline {
    agent any
// SIT753 automatic build demonstration
    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Maven compiles the source code and packages the application as a JAR.'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'JUnit runs unit tests on individual methods and integration tests on interactions between components.'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Checkstyle analyses Java source code for violations of the project coding standards.'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Semgrep scans the source code for potential vulnerabilities such as SQL injection.'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'AWS CodeDeploy deploys the packaged application to the staging EC2 instance.'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'REST Assured sends API requests to the staging application and verifies responses across integrated components.'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'AWS CodeDeploy deploys the same tested package to the production EC2 instance.'
            }
        }
    }
}
//Test 2 build
//Test 3 edit jenkins
//Test 4 jenkins file