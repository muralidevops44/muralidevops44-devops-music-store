pipeline {
  agent any
  tools { maven 'mymaveen' }

  options {
    timestamps()
    timeout(time: 90, unit: 'MINUTES')
    disableConcurrentBuilds()
  }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('1. frontend (Node.js)') {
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

    stage('2. api-gateway (Node.js)') {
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

    stage('3. cart-service (Node.js)') {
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

        stage('4. catalog-service (Java)') {
      steps {
        script {
          withSonarQubeEnv('mysonar') {
            dir('catalog-service/some-folder') {
              sh 'mvn -B -DskipTests clean verify sonar:sonar -Dsonar.projectKey=shop-catalog-service -Dsonar.projectName=shop-catalog-service'
            }
          }
          timeout(time: 5, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: false
          }
        }
      }
    }

    stage('5. inventory-service (.NET)') {
      steps {
        script {
          withSonarQubeEnv('mysonar') {
            dir('inventory-service') {
              sh '''
                export PATH="$PATH:$HOME/.dotnet/tools"
                dotnet tool install --global dotnet-sonarscanner || true
                dotnet sonarscanner begin /k:"shop-inventory-service" /n:"shop-inventory-service" /d:sonar.host.url="$SONAR_HOST_URL" /d:sonar.token="$SONAR_AUTH_TOKEN"
                dotnet build --no-incremental
                dotnet sonarscanner end /d:sonar.token="$SONAR_AUTH_TOKEN"
              '''
            }
          }
          timeout(time: 5, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: false
          }
        }
      }
    }

    stage('6. order-service (Python)') {
      steps {
        script {
          def scannerHome = tool 'mysonar'
          withSonarQubeEnv('mysonar') {
            dir('order-service') {
              sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=shop-order-service -Dsonar.projectName=shop-order-service -Dsonar.sources=. -Dsonar.exclusions=**/.venv/**,**/venv/**,**/__pycache__/**,**/tests/**"
            }
          }
          timeout(time: 5, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: false
          }
        }
      }
    }

    stage('7. shipping-service (Python)') {
      steps {
        script {
          def scannerHome = tool 'mysonar'
          withSonarQubeEnv('mysonar') {
            dir('shipping-service') {
              sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=shop-shipping-service -Dsonar.projectName=shop-shipping-service -Dsonar.sources=. -Dsonar.exclusions=**/.venv/**,**/venv/**,**/__pycache__/**,**/tests/**"
            }
          }
          timeout(time: 5, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: false
          }
        }
      }
    }

    stage('8. payment-service (Ruby)') {
      steps {
        script {
          def scannerHome = tool 'mysonar'
          withSonarQubeEnv('mysonar') {
            dir('payment-service') {
              sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=shop-payment-service -Dsonar.projectName=shop-payment-service -Dsonar.sources=. -Dsonar.exclusions=**/vendor/**,**/node_modules/**"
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
