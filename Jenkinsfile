pipeline {

    agent any

    stages {

        stage('Clone Code') {
            steps {
                git branch: 'main', url: 'https://github.com/itsbhaskar837/nginx-devops-demo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t nginx-devops-demo .'
            }
        }

        stage('Transfer Image') {
            steps {
                sh '''
                docker save nginx-devops-demo | gzip > nginx-devops-demo.tar.gz
                scp nginx-devops-demo.tar.gz devops@192.168.10.15:/home/devops/
                '''
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                ssh devops@192.168.10.15 "
                docker load < /home/devops/nginx-devops-demo.tar.gz
                docker stop nginx-demo || true
                docker rm nginx-demo || true
                docker run -d -p 8080:80 --name nginx-demo nginx-devops-demo
                "
                '''
            }
        }

    }

}
