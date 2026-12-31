pipeline {
    agent any

    tools {
        nodejs 'node-20'
    }

    stages {
        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Lint / Cek Kode') {
            steps {
                sh 'npm run lint'
            }
        }

        stage('Build Next.js') {
            steps {
                sh 'npm run build'
            }
        }
    }

    post {
        success {
            echo 'Mantap! Proyek portfolio-ardan berhasil di-build tanpa error.'
        }
        failure {
            echo 'Ada error waktu build. Cek log di atas!'
        }
    }
}
