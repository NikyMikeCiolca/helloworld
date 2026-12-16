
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

        stage('Rest') {
            steps {
                script {
                    try {
                        startFlask()
                        startWiremock()
                        def rc = bat(returnStatus: true, script: 'python -m pytest --junitxml=result-rest.xml test\\rest')
                        if (rc > 1) {
                            error "Fallo grave en pruebas de integración (rc=${rc})"
                        }
                    } finally {
                        stopPort(5000)
                        stopPort(9090)
                    }
                }
            }
            post {
                always {
                    junit(
                        allowEmptyResults: true,
                        skipMarkingStageUnstable: true,
                        skipMarkingBuildUnstable: true,
                        testResults: 'result-rest.xml'
                        )
                }
            }
        }
    }
}

// funciones auxiliares

def startFlask() {
    bat '''
        @echo off
        start "flask" /B python -m flask --app app.api:api_application run --host 127.0.0.1 --port 5000 > flask.log 2>&1
        curl.exe -fsS --retry 15 --retry-delay 1 --retry-connrefused -o nul http://127.0.0.1:5000/calc/add/1/1
    '''
}

def startWiremock() {
    bat '''
        @echo off
        start "wiremock" /B java -jar "%WIREMOCK_JAR%" --port 9090 --root-dir test\\wiremock > wiremock.log 2>&1
        curl.exe -fsS --retry 15 --retry-delay 1 --retry-connrefused -o nul http://127.0.0.1:9090/calc/sqrt/64
    '''
}

def stopPort(int port) {
    bat(returnStatus: true, script: """@echo off
for /f "tokens=5" %%a in ('netstat -ano ^| findstr :${port} ^| findstr LISTENING') do taskkill /F /T /PID %%a""")
}
