pipeline {
    agent any

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/amalcherif555/2C-ACC1-AmalCherif.git'
            }
        }

        stage('Build & Test Maven') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t backend-app:latest .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker tag backend-app:latest $DOCKER_USER/backend-app:latest
                        docker push $DOCKER_USER/backend-app:latest
                    '''
                }
            }
        }

        stage('Deploiement MySQL') {
            steps {
                sh '''
                    docker network create devops-net || true
                    if [ "$(docker ps -q -f name=^mysql$)" ]; then
                        echo "MySQL est deja lance"
                    else
                        docker rm -f mysql || true
                        docker run -d --name mysql --network devops-net \
                            -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=test_db \
                            -v mysql-data:/var/lib/mysql mysql:8.4
                    fi
                    for i in $(seq 1 30); do
                        docker exec mysql mysqladmin ping -h localhost -proot --silent && break
                        sleep 3
                    done
                '''
            }
        }

        stage('Deploiement backend-app') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        docker rm -f backend-app || true
                        docker pull $DOCKER_USER/backend-app:latest
                        docker run -d --name backend-app --network devops-net --restart on-failure \
                            -p 8089:8080 \
                            -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true" \
                            -e SPRING_DATASOURCE_USERNAME=root \
                            -e SPRING_DATASOURCE_PASSWORD=root \
                            $DOCKER_USER/backend-app:latest
                    '''
                }
            }
        }

        stage('Verification') {
            steps {
                sh 'sleep 40'
                sh 'docker ps'
                sh 'docker logs backend-app'
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
