// D4.2: builds the Nginx image with the DEV backend URL and deploys it over SSH.
// Jenkins credential needed: app-ssh-key.
pipeline {
  agent any

  options {
    disableConcurrentBuilds()
    timestamps()
  }

  triggers {
    githubPush()
  }

  environment {
    ENV_NAME           = 'dev'
    AWS_DEFAULT_REGION = 'ap-southeast-1'
    IMAGE              = "moiz-frontend:${env.BUILD_NUMBER}"
    SSH_OPTS           = '-o StrictHostKeyChecking=accept-new'
  }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Lint') {
      // Static app without dependencies or tests, so this is a syntax check
      steps { sh 'docker run --rm -v "$WORKSPACE:/src:ro" node:22-alpine node --check /src/app.js' }
    }

    stage('Find servers') {
      steps {
        script {
          def lookup = { role, field ->
            sh(returnStdout: true, script: """
              aws ec2 describe-instances \
                --filters "Name=tag:Name,Values=moiz-${env.ENV_NAME}-${role}" "Name=instance-state-name,Values=running" \
                --query "Reservations[0].Instances[0].${field}" --output text""").trim()
          }
          env.BACKEND_IP  = lookup('backend', 'PrivateIpAddress')
          env.FRONTEND_IP = lookup('frontend', 'PrivateIpAddress')
          env.PUBLIC_IP   = lookup('frontend', 'PublicIpAddress')
          if ([env.BACKEND_IP, env.FRONTEND_IP, env.PUBLIC_IP].contains('None')) {
            error 'Frontend or backend EC2 not found. Run the infra pipeline first.'
          }
        }
      }
    }

    stage('Build image') {
      steps { sh 'docker build --build-arg BACKEND_URL="http://$BACKEND_IP:5000" -t "$IMAGE" .' }
    }

    stage('Deploy') {
      steps {
        sshagent(['app-ssh-key']) {
          sh '''#!/bin/bash
            set -euo pipefail
            TARGET="ubuntu@$FRONTEND_IP"
            docker save "$IMAGE" | gzip | ssh $SSH_OPTS "$TARGET" 'gunzip | docker load'
            ssh $SSH_OPTS "$TARGET" "
              docker rm -f frontend 2>/dev/null || true
              docker run -d --name frontend --restart unless-stopped -p 80:80 $IMAGE
              docker image prune -af"
          '''
        }
      }
    }

    stage('Smoke test') {
      steps { sh 'curl -fsS --retry 10 --retry-delay 3 --retry-all-errors -o /dev/null -w "HTTP %{http_code}\\n" "http://$PUBLIC_IP/"' }
    }
  }

  post {
    success { echo "SUCCESS: http://${env.PUBLIC_IP}/ is live" }
    failure { echo "FAILED: ${env.BUILD_URL}console" }
    always  { sh 'docker image rm "$IMAGE" || true' }
  }
}
