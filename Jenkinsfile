pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)   // we will do explicit checkout in our own stage
    }

    environment {
        REPO_URL    = 'https://github.com/skibidicatstoodles/flask-jenkins-ci.git'
        BRANCH      = 'main'
        CREDS_ID    = 'github-pat'
        VENV_DIR    = '.venv'
        BUILD_DIR   = 'build'
        ARTIFACT    = "flaskapp-${BUILD_NUMBER}.tar.gz"
        DEPLOY_DIR  = "/tmp/flask_deploy/flaskapp"
    }

    stages {
        stage('Clone Repository') {
            steps {
                cleanWs()
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: "*/${BRANCH}"]],
                    userRemoteConfigs: [[url: "${REPO_URL}", credentialsId: "${CREDS_ID}"]]
                ])
                sh 'ls -la'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv "${VENV_DIR}"
                    . "${VENV_DIR}/bin/activate"
                    python -m pip install --upgrade pip
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Run Unit Tests') {
            steps {
                sh '''
                    . "${VENV_DIR}/bin/activate"
                    export PYTHONPATH="$PWD"
                    pytest -q
                '''
            }
        }

        stage('Build Application') {
            steps {
                sh '''
                    rm -rf "${BUILD_DIR}"
                    mkdir -p "${BUILD_DIR}"

                    # package everything except venv + build output + git metadata
                    tar --exclude="${VENV_DIR}" --exclude="${BUILD_DIR}" --exclude=".git" \
                        -czf "${BUILD_DIR}/${ARTIFACT}" .

                    ls -lah "${BUILD_DIR}"
                '''
            }
        }

        stage('Deploy Application (Simulated)') {
            steps {
                sh '''
                    rm -rf "${DEPLOY_DIR}"
                    mkdir -p "${DEPLOY_DIR}"
                    tar -xzf "${BUILD_DIR}/${ARTIFACT}" -C "${DEPLOY_DIR}"

                    echo "Deployed to: ${DEPLOY_DIR}"
                    ls -la "${DEPLOY_DIR}"
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'build/*.tar.gz', fingerprint: true
        }
        success {
            echo 'Pipeline completed successfully.'
        }
        failure {
            echo 'Pipeline failed. Copy console output into your write-up (errors section).'
        }
    }
}
