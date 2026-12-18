pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Downloading code from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Checking website files'
                sh '''
                    test -f index.html
                    test -f style.css
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Running basic HTML checks'
                sh '''
                    grep -qi "<html" index.html
                    grep -qi "Welcome to Jenkins CI/CD" index.html
                '''
            }
        }

        stage('Deploy') {
            steps {
                sshagent(credentials: ['ec2-deploy-key']) {
                    sh '''
                        set -e
                        DEPLOY_HOST=ubuntu@172.31.12.163

                        ssh -o StrictHostKeyChecking=accept-new "$DEPLOY_HOST"                             "echo SSH connection successful"

                        scp index.html style.css "$DEPLOY_HOST:/tmp/"

                        ssh "$DEPLOY_HOST"                             "sudo install -m 644 /tmp/index.html /var/www/html/index.html &&
                             sudo install -m 644 /tmp/style.css /var/www/html/style.css &&
                             sudo systemctl reload apache2"
                    '''
                }
            }
        }
    }
}
