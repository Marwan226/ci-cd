pipeline {
  agent any

  environment {
    DOCKER_IMAGE = "marwan226/cicd-nginx"
    DOCKER_TAG   = "latest"
    IMAGE_FULL   = "${DOCKER_IMAGE}:${DOCKER_TAG}"
    CONTAINER_NAME = "cicd_nginx"
    APP_PORT = "8080"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build Image') {
      steps {
        sh "docker build -t ${IMAGE_FULL} ."
      }
    }

    stage('Docker Login & Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                          usernameVariable: 'DOCKER_USER',
                                          passwordVariable: 'DOCKER_PASS')]) {
          sh '''
            echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
            docker push ${IMAGE_FULL}
          '''
        }
      }
    }

    stage('Deploy Locally (WSL)') {
      steps {
        script {
          // Stop and remove old container if exists
          sh "docker rm -f ${CONTAINER_NAME} || true"
          // Run new container
          sh "docker run -d --name ${CONTAINER_NAME} -p ${APP_PORT}:80 ${IMAGE_FULL}"
        }
      }
    }
  }

  post {
    success {
      echo "Pipeline finished successfully. App running at http://localhost:${APP_PORT}"
    }
    failure {
      echo "Pipeline failed. Check logs."
    }
  }
}
