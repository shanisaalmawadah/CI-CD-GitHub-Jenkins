pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/username/namarepo.git'
            }
        }
        stage('Run PHP') {
            steps {
                // Kalau Windows + PowerShell + PHP CLI
                powershell 'php index.php'
                
                // Kalau Linux / Unix, bisa pakai:
                // sh 'php index.php'
            }
        }
    }
}
