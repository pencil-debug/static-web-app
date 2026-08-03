pipeline{

    agent any

    stages{

        stage('checkout'){

            steps{

                git 'https://github.com/pencil-debug/static-web-app.git'

            }

        }

        stage('Build docker image'){

            steps{

                sh 'docker build -t static-web-app:v1 .'

            }

        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                    echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin

                    docker tag static-web:v1 $DOCKER_USER/static-web:v1

                    docker push $DOCKER_USER/static-web:v1
                    '''
                }
            }
        }

    }
}