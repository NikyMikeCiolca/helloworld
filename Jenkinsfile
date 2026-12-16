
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

        stage('Unit') {
            steps {
                script {
                    // Ejecutar las pruebas unitarias midiendo cobertura
                    def rc = bat(returnStatus: true, script: '''
                        python -m coverage run --branch --source=app --omit=app\\__init__.py,app\\api.py -m pytest --junitxml=result-unit.xml test\\unit
                    ''')
                    // rc 1 = algun test falla. rc > 1 = fallo grave
                    if (rc > 1) {
                        error "Fallo grave en pruebas unitarias (rc=${rc})"
                    }
                }
            }
            post {
                always {
                    junit(
                        allowEmptyResults: true,
                        skipMarkingStageUnstable: true,
                        skipMarkingBuildUnstable: true,
                        testResults: 'result-unit.xml'
                    )
                }
            }
        }
    }
}
