pipeline {
    agent any

    stages {
        stage('Deploy Flask') {
            steps {
                sh '''
                cd backend
                pm2 restart flask-backend || pm2 start app.py --name flask-backend
                '''
            }
        }

        stage('Deploy Express') {
            steps {
                sh '''
                cd frontend
                pm2 restart express-frontend || pm2 start server.js --name express-frontend
                '''
            }
        }
    }
}

