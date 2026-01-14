pipeline {
    agent any

    environment {
        ANSIBLE_HOST_KEY_CHECKING = 'False'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('CI - Syntax Check') {
            steps {
                sh 'whoami'
                sh 'ansible-playbook --syntax-check ansible/playbooks/users.yml'
            }
        }

        stage('CI - Dry Run') {
            steps {
                sh '''
                ansible-playbook \
                  -i ansible/inventory/lab.ini \
                  ansible/playbooks/users.yml --check
                '''
            }
        }

        stage('Approval') {
            steps {
                input message: 'Approve user changes'
            }
        }

        stage('CD - Apply Changes') {
            steps {
                sh '''
                ansible-playbook \
                  -i ansible/inventory/lab.ini \
                  ansible/playbooks/users.yml
                '''
            }
        }
    }

    post {
        success {
            echo 'User deployment completed'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}

