pipeline {
  agent any

  options {
    timestamps()
    timeout(time: 45, unit: 'MINUTES')
    disableConcurrentBuilds()
  }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('1. frontend') {
      steps {
        script {
          def scannerHome = tool 'mysonar'
          withSonarQubeEnv('mysonar') {
            dir('frontend') {
              sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=shop-frontend -Dsonar.projectName=shop-frontend -Dsonar.sources=. -Dsonar.exclusions=**/node_modules/**,**/build/**,**/dist/**,**/coverage/**"
            }
          }
          timeout(time: 5, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: false
          }
        }
      }
    }

    stage('2. api-gateway') {
      steps {
        script {
          def scannerHome = tool 'mysonar'
          withSonarQubeEnv('mysonar') {
            dir('api-gateway') {
              sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=shop-api-gateway -Dsonar.projectName=shop-api-gateway -Dsonar.sources=. -Dsonar.exclusions=**/node_modules/**,**/build/**,**/dist/**,**/coverage/**"
            }
          }
          timeout(time: 5, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: false
          }
        }
      }
    }

    stage('3. cart-service') {
      steps {
        script {
          def scannerHome = tool 'mysonar'
          withSonarQubeEnv('mysonar') {
            dir('cart-service') {
              sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=shop-cart-service -Dsonar.projectName=shop-cart-service -Dsonar.sources=. -Dsonar.exclusions=**/node_modules/**,**/build/**,**/dist/**,**/coverage/**"
            }
          }
          timeout(time: 5, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: false
          }
        }
      }
    }
  }

  post { always { cleanWs() } }
}
