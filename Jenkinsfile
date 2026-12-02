pipeline {
    agent { label 'docker-agent' }

    environment {
        IMAGE_NAME = 'knraki1989/my-docker-image'
    }

    stages {
        stage('Git Checkout') {
            steps {
                echo 'Source code is ready'
            }
        }

        stage('Docker Build') {
    steps {
        echo 'Checking Docker connectivity'

        sh '''
            docker version
            docker ps
            docker build -t knraki1989/my-docker-image:latest .
        '''
    }
}

        stage('Docker Login & Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push $IMAGE_NAME:$BUILD_NUMBER
                        docker tag $IMAGE_NAME:$BUILD_NUMBER $IMAGE_NAME:latest
                        docker push $IMAGE_NAME:latest
                        docker logout
                    '''
                }
            }
        }
    }
}
