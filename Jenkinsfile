pipeline {
    agent any

    stages {
        stage('Fetch Code') {
            steps {
                git branch: 'main', credentialsId: 'github-token', url: 'https://github.com/Kesavkrish01/git-test.git'
            }
        }
        stage('Install Apache'){
            steps {
                sh 'sudo yum install httpd -y '
            }
        }
                
        stage('Deploy Application'){
            steps {
                deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: '9603c5bd-6835-40d8-a6ab-59751eb662c2', path: '', url: 'http://192.168.44.130:9090')], contextPath: null, war: '**/*.war'
            }
        }
        
    }
}
 
