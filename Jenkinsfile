
pipeline {
    agent any

    environment {
        IMAGE_TAG = "${env.GIT_COMMIT.take(7)}"
    }

    stages {

        stage('Verify') {
            steps {
                sh '''
                    set -e

                    echo "=================================="
                    echo "     EventRo CI/CD Pipeline"
                    echo "=================================="

                    echo "Git commit: $GIT_COMMIT"
                    echo "Docker image tag: $IMAGE_TAG"

                    node --version
                    npm --version
                    docker --version
                    docker compose version
                    docker ps
                '''
            }
        }

        stage('Frontend Build') {
            steps {
                sh '''
                    set -e

                    echo "Building frontend using Node 24..."

                    docker build \
                        --target build \
                        -t eventro-frontend-build:$IMAGE_TAG \
                        ./frontend

                    echo "Frontend build completed successfully"
                '''
            }
        }

        stage('Backend CI') {
            steps {
                sh '''
                    set -e

                    echo "Starting Backend CI..."

                    docker network rm eventro-ci-network 2>/dev/null || true
                    docker rm -f eventro-ci-backend eventro-ci-mongodb 2>/dev/null || true

                    docker network create eventro-ci-network

                    docker run -d \
                        --name eventro-ci-mongodb \
                        --network eventro-ci-network \
                        --health-cmd="mongosh --quiet --eval 'db.adminCommand({ping:1})'" \
                        --health-interval=5s \
                        --health-timeout=5s \
                        --health-retries=10 \
                        mongo:7.0

                    echo "Waiting for MongoDB..."

                    for i in $(seq 1 30); do
                        STATUS=$(docker inspect \
                            --format='{{.State.Health.Status}}' \
                            eventro-ci-mongodb)

                        if [ "$STATUS" = "healthy" ]; then
                            echo "MongoDB is healthy"
                            break
                        fi

                        if [ "$STATUS" = "unhealthy" ]; then
                            echo "MongoDB health check failed"
                            exit 1
                        fi

                        sleep 2
                    done

                    test "$(docker inspect \
                        --format='{{.State.Health.Status}}' \
                        eventro-ci-mongodb)" = "healthy"

                    echo "Building backend image..."

                    docker build \
                        -t eventro-backend:$IMAGE_TAG \
                        ./backend

                    echo "Starting backend CI container..."

                    docker run -d \
                        --name eventro-ci-backend \
                        --network eventro-ci-network \
                        -e PORT=5050 \
                        -e MONGO_URI=mongodb://eventro-ci-mongodb:27017/eventro-ci \
                        eventro-backend:$IMAGE_TAG

                    echo "Waiting for backend startup..."
                    sleep 5

                    echo "Testing backend API..."

                    docker run --rm \
                        --network eventro-ci-network \
                        curlimages/curl:8.12.1 \
                        --fail http://eventro-ci-backend:5050/

                    echo "Backend CI completed successfully"
                '''
            }
        }

        stage('Build Production Images') {
            steps {
                sh '''
                    set -e

                    echo "Building production backend image..."

                    docker build \
                        -t eventro-backend:$IMAGE_TAG \
                        ./backend

                    echo "Building production frontend image..."

                    docker build \
                        -t eventro-frontend:$IMAGE_TAG \
                        ./frontend

                    echo "Production images built successfully"
                '''
            }
        }

        stage('Deploy Locally') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'eventro-backend-env',
                        variable: 'BACKEND_ENV_FILE'
                    )
                ]) {
                    sh '''
                        set -e

                        echo "Deploying EventRo locally..."

                        BACKEND_ENV_FILE="$BACKEND_ENV_FILE" \
                        IMAGE_TAG="$IMAGE_TAG" \
                        docker compose \
                            -p eventro-local \
                            -f docker-compose.local.yml \
                            up -d --remove-orphans

                        echo "Checking deployment status..."

                        docker compose \
                            -p eventro-local \
                            -f docker-compose.local.yml \
                            ps

                        echo "Local deployment completed"
                    '''
                }
            }
        }
    }

    post {
        always {
            echo 'Cleaning up temporary CI resources...'

            sh '''
                docker rm -f eventro-ci-backend 2>/dev/null || true
                docker rm -f eventro-ci-mongodb 2>/dev/null || true
                docker network rm eventro-ci-network 2>/dev/null || true
            '''
        }

        success {
            echo 'EventRo CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'EventRo CI/CD Pipeline failed. Check the Console Output.'
        }
    }
}
