pipeline {
    agent any
    environment {
        APP_NAME = 'mywebapp2'
        DOCKER_IMAGE = 'mytomcat2:9.0'
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/ArpitaKadtane/mywebapp2.git'
            }
        }
        stage('Build (Maven)') {
            steps {
                bat 'mvn -B clean package'
            }
        }
        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %DOCKER_IMAGE% tomcat-docker'
            }
        }
        stage('Deploy to Tomcat') {
            steps {
                bat 'docker rm -f tomcat2 || echo "No old container"'
                bat 'docker run -d --name tomcat2 -p 9091:8080 %DOCKER_IMAGE%'
                bat 'docker cp target\\mywebapp2.war tomcat2:/usr/local/tomcat/webapps/'
                bat 'docker restart tomcat2'
            }
        }
    }
}
