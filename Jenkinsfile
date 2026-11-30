pipeline {
    agent any

    stages {
        stage('Validate') {
            steps {
                sh '''
                    test -f index.html
                    test -f style.css
                    echo "Website files validated"
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    echo "Starting deployment..."
                    cp index.html style.css /var/www/html/
                    echo "Deployment completed successfully!"
                '''
            }
        }
    }
}
