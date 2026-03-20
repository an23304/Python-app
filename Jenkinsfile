pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/mrlandscape20/b9-python-app.git'
            }
        }

        stage('Build Image') {
            steps {
                sh '''
                echo "=== Build Python Image ==="
                sudo podman build -t python-app:latest .
                '''
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                echo "=== Deploy Python Container ==="
                sudo podman rm -f python-app || true
                sudo podman run -d \
                    --name python-app \
                    -p 5000:5000 \
                    python-app:latest
                '''
            }
        }
    }
}
