pipeline {
  agent any

  environment {
    MVN = "${tool 'maven'}/bin/mvn"
    NEXUS = "http://host.docker.internal:8081"
    SONAR = "http://host.docker.internal:9000"
  }

  stages {

    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build') {
      steps {
        sh "${MVN} clean package -DskipTests=false"
      }
    }

    stage('SonarQube Scan') {
      steps {
        withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
          sh """
            ${MVN} sonar:sonar \
              -Dsonar.host.url=${SONAR} \
              -Dsonar.login=${SONAR_TOKEN}
          """
        }
      }
    }

    stage('Deploy to Nexus') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'nexus-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
          sh """
            ${MVN} deploy \
              -DaltDeploymentRepository=internal::default::${NEXUS}/repository/maven-releases/ \
              -Dnexus.username=${USER} \
              -Dnexus.password=${PASS}
          """
        }
      }
    }
  }

  post {
    success { echo "Pipeline Success!" }
    failure { echo "Pipeline Failed!" }
  }
}

