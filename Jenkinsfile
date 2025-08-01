pipeline {
  agent any
  stages {
    stage('Clone') {
      steps {
        git 'https://github.com/Smolke9/Jenkin-Docker-NGINX-Build-Deployement.git'
      }
    }
    stage('Build Docker Image') {
      steps {
        sh 'docker build -t nginxapp .'
      }
    }
    stage('Run Docker Container') {
      steps {
        sh 'docker run -d -p 80:80 nginxapp'
      }
    }
  }
}
