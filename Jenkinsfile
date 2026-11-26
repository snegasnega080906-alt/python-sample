pipeline{
    agent any
    stages{
        stage('build'){
            steps{
                echo "build start"
            }
        }
        stages('test'){
            steps{
                sh "python3 --version"
            }
        }
        stages('deploy'){
            steps{
                sh "python3 app.py"
            }
        }
    }
}
