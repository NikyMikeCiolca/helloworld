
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

        stage('Static') {
            steps {
                script {
                    bat 'python -m flake8 --exit-zero --format=pylint app > flake8.out'

                    recordIssues tools: [
                        flake8(name: 'Flake8', pattern: 'flake8.out')
                    ],
                    skipPublishingChecks: true

                    int n = countLines('flake8.out')
                    echo "Hallazgos flake8: ${n}"

                    checkThreshold(n, 8, 10, 'flake8')
                }
            }
        }

        stage('Security Test') {
            steps {
                script {
                    bat 'python -m bandit --exit-zero -r app -f sarif -o bandit.sarif'

                    recordIssues(
                        enabledForFailure: true,
                        skipPublishingChecks: true,
                        tools: [
                            sarif(
                                id: 'bandit',
                                name: 'Bandit',
                                pattern: 'bandit.sarif'
                            )
                        ]
                    )

                    int n = countSarifFindings('bandit.sarif')

                    echo "Hallazgos Bandit: ${n}"

                    checkThreshold(n, 2, 4, 'bandit')
                }
            }
        }
        stage('Performance') {
            steps {
                script {
                    try {
                        startFlask()
                        bat '''
                            if exist flask.jtl del flask.jtl
                            call "%JMETER_BAT%" -n -t test\\jmeter\\flask.jmx -l flask.jtl
                        '''
                        perfReport sourceDataFiles: 'flask.jtl'
                    } finally {
                        stopPort(5000)
                    }
                }
            }
        }

        stage('Coverage') {
            steps {
                bat 'python -m coverage xml -o coverage.xml'
                recordCoverage(
                    enabledForFailure: true,
                    tools: [[parser: 'COBERTURA', pattern: 'coverage.xml']],
                    sourceCodeRetention: 'EVERY_BUILD',
                    qualityGates: [
                        [threshold: 95.0, metric: 'LINE',   baseline: 'PROJECT', criticality: 'UNSTABLE'],
                        [threshold: 85.0, metric: 'LINE',   baseline: 'PROJECT', criticality: 'FAILURE'],
                        [threshold: 90.0, metric: 'BRANCH', baseline: 'PROJECT', criticality: 'UNSTABLE'],
                        [threshold: 80.0, metric: 'BRANCH', baseline: 'PROJECT', criticality: 'FAILURE']
                    ]
                )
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

int countLines(String file) {
    def out = bat(
        returnStdout: true,
        script: "@python -c \"print(sum(1 for l in open('${file}') if l.strip()))\""
    )
    return out.trim().toInteger()
}

def checkThreshold(int n, int unstableAt, int failAt, String tool) {
    if (n >= failAt) {
        catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
            error("${tool}: ${n} hallazgos (>= ${failAt})")
        }
    } else if (n >= unstableAt) {
        unstable("${tool}: ${n} hallazgos (>= ${unstableAt})")
    }
}

int countSarifFindings(String file) {
    def out = bat(
        returnStdout: true,
        script: """@python -c "import json; d=json.load(open('${file}', encoding='utf-8')); print(len(d['runs'][0].get('results', [])))" """
    )
    return out.trim().toInteger()
}