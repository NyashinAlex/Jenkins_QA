pipeline {
    agent any

    parameters {
        choice(name: 'DEPLOY_ENV', choices: ['dev', 'staging', 'production'])
        booleanParam(name: 'RUN_TESTS', defaultValue: true)
        booleanParam(name: 'RUN_COVERAGE', defaultValue: true)
        booleanParam(name: 'BUILD_DOCKER', defaultValue: true)
        booleanParam(name: 'DEPLOY', defaultValue: false)
        string(name: 'DOCKER_REGISTRY', defaultValue: 'docker.io/nyashinalex')
        choice(name: 'NOTIFICATION_LEVEL', choices: ['all', 'failure-only', 'none'])
    }

    environment {
        APP_NAME = 'flask-app'
        VERSION = "1.0.${BUILD_NUMBER}-${GIT_SHORT_COMMIT}"
        IMAGE_TAG = "${params.DEPLOY_ENV}-${VERSION}"
    }

    stages {
        stage('Git Information') {
            steps {
                script {
                    env.GIT_SHORT_COMMIT = "${env.GIT_COMMIT}.take(7)"
                    env.DEPLOY_URL = sh(
                        script: "grep '^API_URL=' configs/config.${params.DEPLOY_ENV}.env | cut -d '=' -f2-",
                        returnStdout: true
                    ).trim()

                    echo "DEPLOY_ENV = ${params.DEPLOY_ENV}"
                    echo "RUN_TESTS = ${params.RUN_TESTS}"
                    echo "RUN_COVERAGE = ${params.RUN_COVERAGE}"
                    echo "BUILD_DOCKER = ${params.BUILD_DOCKER}"
                    echo "DEPLOY = ${params.DEPLOY}"
                    echo "DOCKER_REGISTRY = ${params.DOCKER_REGISTRY}"
                    echo "NOTIFICATION_LEVEL = ${params.NOTIFICATION_LEVEL}"

                    echo "APP_NAME = ${env.APP_NAME}"
                    echo "GIT_SHORT_COMMIT = ${env.GIT_SHORT_COMMIT}"
                    echo "VERSION = ${env.VERSION}"
                    echo "IMAGE_TAG = ${env.IMAGE_TAG}"
                    echo "DEPLOY_URL = ${env.DEPLOY_URL}"

                    def commitTime = sh(
                        script: "git log -1 --pretty=format:'%cI'",
                        returnStdout: true
                    ).trim()
                    def commitMsg = sh(
                        script: 'git log -1 --pretty=%B',
                        returnStdout: true
                    ).trim()
                    def commit5Msg = sh(
                        script: 'git log -5 --pretty=%B',
                        returnStdout: true
                    ).trim()

                    echo "GIT_AUTHOR_NAME = ${env.GIT_AUTHOR_NAME}"
                    echo "GIT_AUTHOR_EMAIL = ${env.GIT_AUTHOR_EMAIL}"
                    echo "GIT_TIME_COMMIT = ${commitTime}"
                    echo "FIVE_LAST_MSG_COMMIT = ${commit5Msg}"

                    if (commitMsg.contains('[skip ci]')) {
                        echo "Skipping build as requested"
                        currentBuild.result = 'ABORTED'
                        return
                    }
                }
            }
        }

        stage('Validate Configuration') {
            steps {
                script {
                    env.ENVIRONMENT = sh(
                        script: "grep '^ENVIRONMENT=' configs/config.${params.DEPLOY_ENV}.env | cut -d '=' -f2-",
                        returnStdout: true
                    ).trim()
                    env.PORT = sh(
                        script: "grep '^PORT=' configs/config.${params.DEPLOY_ENV}.env | cut -d '=' -f2-",
                        returnStdout: true
                    ).trim()
                    env.DEBUG = sh(
                        script: "grep '^DEBUG=' configs/config.${params.DEPLOY_ENV}.env | cut -d '=' -f2-",
                        returnStdout: true
                    ).trim()
                    env.DATABASE_URL = sh(
                        script: "grep '^DATABASE_URL=' configs/config.${params.DEPLOY_ENV}.env | cut -d '=' -f2-",
                        returnStdout: true
                    ).trim()

                    echo "ENVIRONMENT = ${env.ENVIRONMENT}"
                    echo "PORT = ${env.PORT}"
                    echo "DEBUG = ${env.DEBUG}"
                    echo "DATABASE_URL = ${env.DATABASE_URL}"
                    echo "API_URL = ${env.API_URL}"
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('flask-app') {
                    sh 'pip3 install -r requirements.txt --break-system-packages'
                    sh 'cat requirements.txt'
                }
            }
        }

        stage('Code Quality') {
            when {
                anyOf {
                    branch 'main'
                    expression { return params.RUN_CODE_QUALITY == true }
                }
            }

            steps {
                dir('flask-app') {
                    sh '''
                        echo "Syntax check"
                        find . -name "*.py" > py_list
                        while read f; do
                            echo "Checking $f"
                            python3 -m py_compile "$f"
                        done < py_list
                        echo "Syntax OK"
                    '''

                    sh '''
                        echo "Lines of code"
                        total=$(find . -name "*.py" -exec wc -l {} + | tail -n 1 | awk '{print $1}')
                        echo "Total lines: $total"
                    '''
                }
            }
        }

        stage('Parallel Tests') {
            parallel {
                stage('Unit Tests') {
                    when {
                        expression { params.RUN_TESTS }
                    }

                    steps {
                        sh '''
                            mkdir -p test-results
                            pytest test_app.py -v --junitxml=test-results/results.xml
                        '''
                        junit 'test-results/*.xml'
                        archiveArtifacts artifacts: 'test-results/*.xml', fingerprint: true
                    }
                }

                stage('Coverage Analysis') {
                    when {
                        expression { params.RUN_COVERAGE == true }
                    }

                    steps {
                        dir('flask-app') {
                            sh '''
                                coverage run -m pytest
                                coverage report --fail-under=70
                                coverage html
                            '''
                            archiveArtifacts artifacts: 'htmlcov/**', fingerprint: true
                        }
                    }
                }
            }
        }

        stage('Build Docker Image') {
            when {
                expression { params.BUILD_DOCKER == true }
            }

            steps {
                script {
                    customImage = docker.build(
                        "my-app:${DOCKER_REGISTRY}/${APP_NAME}:${IMAGE_TAG}",
                        "--build-arg APP_VERSION=${env.BUILD_NUMBER} " +
                        "--build-arg BUILD_TIME=${System.currentTimeMillis()} " +
                        "--build-arg GIT_COMMIT=${env.GIT_COMMIT} " +
                        "--build-arg ENVIRONMENT=${env.ENVIRONMENT} " +
                        "--build-arg GIT_BRANCH=${env.GIT_BRANCH} ./go-app"
                    )

                    customImage.tag("my-app:${DOCKER_REGISTRY}/${APP_NAME}", "latest-${GIT_BRANCH}")

                    sh "docker images | grep ${APP_NAME}"
                }
            }
        }

        stage('Test Docker Container') {
            when {
                expression { params.BUILD_DOCKER == true }
            }

            steps {
                script {
                    sh """
                        docker run -d -p 5000:5000 --name ${env.APP_NAME} \
                        ${params.DOCKER_REGISTRY}/${env.APP_NAME}:${env.IMAGE_TAG}
                    """

                   sh 'sleep 20'
                   sh "curl -f http://172.17.0.1:5000/health"

                   sh """
                       docker stop ${env.APP_NAME} || true
                       docker rm ${env.APP_NAME} || true
                   """
                }
            }
        }

        stage('Push to Registry') {
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                    expression { params.BUILD_DOCKER == true }
                }
            }

            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-credentials') {
                        customImage.push("${env.IMAGE_TAG}")
                        customImage.push("latest-${BRANCH_NAME}")
                        if(env.BRANCH_NAME == 'maim') {
                            customImage.push('latest')
                        }
                    }
                }
            }
        }

        stage('Deploy') {
            when {
                expression { params.DEPLOY == true }
            }

            steps {
                script {
                    if (params.DEPLOY_ENV == 'production') {
                        input message: "Deploy to PRODUCTION?"
                    }

                    sh """
                        docker run -d -p 5000:5000 --name ${env.APP_NAME} \
                        ${params.DOCKER_REGISTRY}/${env.APP_NAME}:${env.IMAGE_TAG}
                    """
                }
            }
        }

        stage('Health Check') {
            when {
                expression { params.DEPLOY == true }
            }

            steps {
                sh 'sleep 20'
                sh "curl -f http://172.17.0.1:5000/health"
            }
        }

        stage('Smoke Tests') {
            when {
                expression { params.DEPLOY_ENV = 'production' }
            }

            steps {
                sh "curl -f http://172.17.0.1:5000/health"
                sh "curl -f http://172.17.0.1:5000/api/info"
                sh "curl -f http://172.17.0.1:5000/api/metrics"
                sh "curl -f http://172.17.0.1:5000/api/config"
                sh "curl -f http://172.17.0.1:5000/api/status"
            }
        }

        stage('Generate Reports') {
            steps {
                script {
                    def report = """
                        Build Version:        ${env.BUILD_NUMBER}
                        Git Commit:           ${params.GIT_SHORT_COMMIT}
                        Git Branch:           ${env.GIT_BRANCH}
                        Deploy Environment:   ${params.DEPLOY}

                        Test Result:
                        sh 'cat test-results/results.xml'

                        Coverage Percent:     ${coveragePercent}
                        Docker Image Size:    ${dockerImageSize}

                        Stage Times:
                        ${System.currentTimeMillis()}
                        """

                        writeFile file: "build-report.txt", text: report

                        if(params.DEPLOY_ENV == 'production') {
                           def changelog = sh '''
                                LAST_TAG=$(git describe --tags --abbrev=0)
                                echo "Last tag: $LAST_TAG" > changelog.txt
                                echo "" >> changelog.txt
                                git log $LAST_TAG..HEAD --pretty=format:"%h %s (%an, %ad)" --date=short >> changelog.txt
                            '''
                            writeFile file: "changelog.txt", text: changelog
                        }
                }
            }
        }
    }

    post {
        success {
            script {
                if(params.NOTIFICATION_LEVEL == 'all' || params.NOTIFICATION_LEVEL != 'none') {
                    echo """
                    Build Success
                    ${env.BUILD_NAME}-${env.BUILD_NUMBER}
                    ${params.BRANCH_NAME}-${env.GIT_SHORT_COMMIT}
                    ${System.currentTimeMillis()}
                    ${env.BUILD_URL}
                    """

                    if(params.DEPLOY) {
                        echo "Deploy env: ${params.DEPLOY_ENV}"
                    }

                    if(params.DEPLOY_ENV == 'production') {
                        echo "Deploy in production"
                    }
                }
            }
        }

        failure {
            script {
                if(params.NOTIFICATION_LEVEL == 'failure-only' || params.NOTIFICATION_LEVEL != 'none') {
                    echo """
                    Build Failure
                    ${env.BUILD_NAME}-${env.BUILD_NUMBER}
                    ${params.BRANCH_NAME}-${params.GIT_SHORT_COMMIT}
                    ${System.currentTimeMillis()}
                    ${env.BUILD_URL}
                    """

                    if(params.DEPLOY == true) {
                        sh "${params.DEPLOY_ENV}"
                    }

                    if(params.DEPLOY_ENV == 'production') {
                        sh 'Deploy in production'
                    }
                }
            }
        }

        unstable {
            script {
                if(params.NOTIFICATION_LEVEL == 'all' || params.NOTIFICATION_LEVEL != 'none') {
                    echo """
                    Build Unstable
                    ${env.BUILD_NAME}-${env.BUILD_NUMBER}
                    ${params.BRANCH_NAME}-${params.GIT_SHORT_COMMIT}
                    ${System.currentTimeMillis()}
                    ${env.BUILD_URL}
                    """

                    if(params.DEPLOY == true) {
                        sh "${params.DEPLOY_ENV}"
                    }

                    if(params.DEPLOY_ENV == 'production') {
                        sh 'Deploy in production'
                    }
                }
            }
        }

        always {
            archiveArtifacts artifacts: 'build-report.txt', fingerprint: true
            archiveArtifacts artifacts: 'changelog.txt', fingerprint: true
            sh """
                docker stop ${env.APP_NAME} || true
                docker rm ${env.APP_NAME} || true
            """

            echo "DEPLOY_ENV = ${params.DEPLOY_ENV}"
            echo "RUN_TESTS = ${params.RUN_TESTS}"
            echo "RUN_COVERAGE = ${params.RUN_COVERAGE}"
            echo "BUILD_DOCKER = ${params.BUILD_DOCKER}"
            echo "DEPLOY = ${params.DEPLOY}"
            echo "DOCKER_REGISTRY = ${params.DOCKER_REGISTRY}"
            echo "NOTIFICATION_LEVEL = ${params.NOTIFICATION_LEVEL}"

            echo "APP_NAME = ${env.APP_NAME}"
            echo "GIT_SHORT_COMMIT = ${env.GIT_SHORT_COMMIT}"
            echo "VERSION = ${env.VERSION}"
            echo "IMAGE_TAG = ${env.IMAGE_TAG}"
            echo "DEPLOY_URL = ${env.DEPLOY_URL}"
        }
    }
}