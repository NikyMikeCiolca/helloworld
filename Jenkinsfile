
pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    stages {

        stage('Get Code') {
            steps {

                checkout scm

                bat '''
                    echo ===== INFORMACION DEL AGENTE =====
                    whoami
                    hostname

                    echo ===== WORKSPACE =====
                    echo %WORKSPACE%

                    echo ===== ARCHIVOS DEL PROYECTO =====
                    dir

                    echo ===== VERSIONES =====
                    python --version
                    git --version

                    echo ===== COMMIT DESCARGADO =====
                    git rev-parse --short HEAD
                '''
            }
        }

    }
}
