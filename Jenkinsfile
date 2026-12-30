
pipeline {

    agent any

    environment {
        IMAGE_NAME = "hello-world-app"
        APP_SERVER = "107.20.81.82"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Poojaaksha/Jekins-docker-demo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Save Docker Image') {
            steps {
                sh '''
                    docker save ${IMAGE_NAME}:${BUILD_NUMBER} \
                    -o ${IMAGE_NAME}.tar
                '''
            }
        }

        stage('Transfer Image') {
            steps {
                sshagent(credentials: ['app-server-ssh']) {
                    sh '''
                        scp ${IMAGE_NAME}.tar \
                        ubuntu@${APP_SERVER}:/tmp/${IMAGE_NAME}.tar
                    '''
                }
            }
        }

        stage('Deploy Application') {
            steps {
                sshagent(credentials: ['app-server-ssh']) {
                    sh '''
                        ssh ubuntu@${APP_SERVER} "
                            set -e

                            sudo docker load -i /tmp/${IMAGE_NAME}.tar

                            sudo docker rm -f ${IMAGE_NAME} || true

                            sudo docker run -d \
                                --name ${IMAGE_NAME} \
                                --restart unless-stopped \
                                -p 80:80 \
                                ${IMAGE_NAME}:${BUILD_NUMBER}

                            sudo rm -f /tmp/${IMAGE_NAME}.tar
                        "
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins console output.'
        }
    }
}
