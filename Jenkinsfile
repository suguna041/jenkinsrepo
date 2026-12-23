
pipeline {
    agent any

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['DEV', 'QA', 'PROD'],
            description: 'Select deployment environment'
        )

        booleanParam(
            name: 'BACKUP',
            defaultValue: false,
            description: 'Perform backup before deployment'
        )

        string(
            name: 'APP_VERSION',
            defaultValue: '1.0',
            description: 'Enter application version'
        )
    }

    environment {
        APP_NAME = 'my-app'
        VERSION = '2.0'
    }

    stages {

        stage('Build') {
            environment {
                VERSION = '3.0'
            }

            steps {
                echo "Building ${env.APP_NAME}"
                echo "Build VERSION: ${env.VERSION}"
                echo "Application Version: ${params.APP_VERSION}"
            }
        }

        stage('Test') {
            steps {
                echo 'Hello Jenkins'
                echo 'Testing my first Pipeline'
                echo "Testing ${env.APP_NAME}"
                echo "Test VERSION: ${env.VERSION}"
                echo "Application Version: ${params.APP_VERSION}"
                echo 'Pipeline code fetched from GitHub'
                echo 'Testing Poll SCM automatic trigger'
                echo 'Testing GitHub webhook trigger'
                 echo 'Testing GitHub webhook trigger'
                
            }
        }

        stage('Approval') {
            when {
                expression {
                    params.ENVIRONMENT == 'PROD'
                }
            }

            steps {
                input(
                    message: 'Do you approve production deployment?',
                    ok: 'Approve'
                )
            }
        }

        stage('Deploy') {
            when {
                expression {
                    params.ENVIRONMENT == 'PROD'
                }
            }

            steps {
                echo "Deploying to ${params.ENVIRONMENT}"
                echo "Application Version: ${params.APP_VERSION}"
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed'
        }

        success {
            echo 'Pipeline executed successfully'
        }

        failure {
            echo 'Pipeline failed'
        }
    }
}
