
pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    environment {
        PYTHONPATH   = "${WORKSPACE}"
        WIREMOCK_JAR = 'C:\\tools\\wiremock\\wiremock-jre8-standalone-2.35.2.jar'
        JMETER_BAT   = 'C:\\apache-jmeter-5.6.3\\bin\\jmeter.bat'
    }

    stages {
        stage('Get Code') {
            steps {
                checkout scm
                bat 'whoami & hostname & echo %WORKSPACE%'
            }
        }
    }
}
