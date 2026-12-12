
pipeline {
    agent {
        kubernetes {
            cloud 'kubernetes'
            yaml '''
apiVersion: v1
kind: Pod
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
  containers:
    - name: jnlp
      image: jenkins/inbound-agent:3391.va_37fa_a_305d6d-1-jdk25
      imagePullPolicy: IfNotPresent
      resources:
        requests:
          cpu: "100m"
          memory: "256Mi"
        limits:
          cpu: "500m"
          memory: "512Mi"
    - name: node
      image: node:24-alpine
      imagePullPolicy: IfNotPresent
      command:
        - cat
      tty: true
      resources:
        requests:
          cpu: "200m"
          memory: "256Mi"
        limits:
          cpu: "1000m"
          memory: "768Mi"
'''
        }
    }

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout()
        timeout(time: 15, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '5'))
    }

    environment {
        CI = 'true'
        NPM_CONFIG_CACHE = "${WORKSPACE}/.npm-cache"
        NODE_OPTIONS = '--max-old-space-size=512'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Environment') {
            steps {
                container('node') {
                    sh '''
                        node --version
                        npm --version
                        id
                        pwd
                        test -w .
                    '''
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                container('node') {
                    dir('frontend') {
                        sh 'npm ci --no-audit --no-fund'
                    }
                }
            }
        }

        stage('Code Quality') {
            steps {
                container('node') {
                    dir('frontend') {
                        sh 'npm run lint'
                    }
                }
            }
        }

        stage('Build React Application') {
            steps {
                container('node') {
                    dir('frontend') {
                        sh 'npm run build'
                    }
                }
            }
        }

        stage('Verify Build Output') {
            steps {
                container('node') {
                    dir('frontend') {
                        sh '''
                            test -s dist/index.html
                            du -sh dist
                            ls -lah dist
                        '''
                    }
                }
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts(
                    artifacts: 'frontend/dist/**',
                    fingerprint: true
                )
            }
        }
    }

    post {
        success {
            echo 'React CI pipeline completed successfully.'
        }
        failure {
            echo 'Pipeline failed. Review the stage logs.'
        }
        always {
            echo "Build result: ${currentBuild.currentResult}"
        }
    }
}
