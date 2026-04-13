pipeline {
    agent any

    environment {
        MOVIE_IMAGE = 'hansho94/movie-service'
        CAST_IMAGE = 'hansho94/cast-service'
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
    }

    stages {
        stage('Build Movie') {
            steps {
                script {
                    docker.build("${MOVIE_IMAGE}:latest", './movie-service')
                }
            }
        }
        stage('Build Cast') {
            steps {
                script {
                    docker.build("${CAST_IMAGE}:latest", './cast-service')
                }
            }
        }
        stage('Push Images') {
            steps {
                script {
                    docker.withRegistry('https://registry.hub.docker.com', 'dockerhub-creds') {
                        docker.image("${MOVIE_IMAGE}:latest").push()
                        docker.image("${CAST_IMAGE}:latest").push()
                    }
                }
            }
        }
        stage('Deploy Dev') {
            steps {
                sh '''
                    kubectl apply -f postgres.yaml -n dev
                    sleep 10
                    helm upgrade --install movie ./charts \
                      --set image.repository=${MOVIE_IMAGE} \
                      --set service.nodePort=30001 \
                      --set env.DATABASE_URI=postgresql://movie_db_username:movie_db_password@movie-db/movie_db_dev \
                      --set env.CAST_SERVICE_HOST_URL=http://cast-fastapiapp:80/api/v1/casts/ \
                      -n dev
                    helm upgrade --install cast ./charts \
                      --set image.repository=${CAST_IMAGE} \
                      --set service.nodePort=30002 \
                      --set env.DATABASE_URI=postgresql://cast_db_username:cast_db_password@cast-db/cast_db_dev \
                      -n dev
                '''
            }
        }
        stage('Deploy QA') {
            steps {
                sh '''
                    kubectl apply -f postgres.yaml -n qa
                    sleep 10
                    helm upgrade --install movie ./charts \
                      --set image.repository=${MOVIE_IMAGE} \
                      --set service.nodePort=30003 \
                      --set env.DATABASE_URI=postgresql://movie_db_username:movie_db_password@movie-db/movie_db_dev \
                      --set env.CAST_SERVICE_HOST_URL=http://cast-fastapiapp:80/api/v1/casts/ \
                      -n qa
                    helm upgrade --install cast ./charts \
                      --set image.repository=${CAST_IMAGE} \
                      --set service.nodePort=30004 \
                      --set env.DATABASE_URI=postgresql://cast_db_username:cast_db_password@cast-db/cast_db_dev \
                      -n qa
                '''
            }
        }
        stage('Deploy Staging') {
            steps {
                sh '''
                    kubectl apply -f postgres.yaml -n staging
                    sleep 10
                    helm upgrade --install movie ./charts \
                      --set image.repository=${MOVIE_IMAGE} \
                      --set service.nodePort=30005 \
                      --set env.DATABASE_URI=postgresql://movie_db_username:movie_db_password@movie-db/movie_db_dev \
                      --set env.CAST_SERVICE_HOST_URL=http://cast-fastapiapp:80/api/v1/casts/ \
                      -n staging
                    helm upgrade --install cast ./charts \
                      --set image.repository=${CAST_IMAGE} \
                      --set service.nodePort=30006 \
                      --set env.DATABASE_URI=postgresql://cast_db_username:cast_db_password@cast-db/cast_db_dev \
                      -n staging
                '''
            }
        }
        stage('Deploy Prod') {
            when {
                branch 'master'
            }
            steps {
                input message: 'Déployer en production ?', ok: 'Deploy'
                sh '''
                    kubectl apply -f postgres.yaml -n prod
                    sleep 10
                    helm upgrade --install movie ./charts \
                      --set image.repository=${MOVIE_IMAGE} \
                      --set service.nodePort=30007 \
                      --set env.DATABASE_URI=postgresql://movie_db_username:movie_db_password@movie-db/movie_db_dev \
                      --set env.CAST_SERVICE_HOST_URL=http://cast-fastapiapp:80/api/v1/casts/ \
                      -n prod
                    helm upgrade --install cast ./charts \
                      --set image.repository=${CAST_IMAGE} \
                      --set service.nodePort=30008 \
                      --set env.DATABASE_URI=postgresql://cast_db_username:cast_db_password@cast-db/cast_db_dev \
                      -n prod
                '''
            }
        }
    }
}
