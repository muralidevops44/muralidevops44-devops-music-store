node {
  stage('SCM') {
    checkout scm
  }

  def scannerHome = tool 'SonarScanner'
  def mvn = tool 'mymaven'

  stage('api-gateway') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=api-gateway"
    }
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar-token'
  }

  stage('cart-service') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=cart-service-nodejs"
    }
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar-token'
  }

  stage('frontend') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=frontend-nodejs"
    }
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar-token'
  }

  stage('catalog-service (Java)') {
    dir('services/catalog-service') {
      withSonarQubeEnv() {
        sh "${mvn}/bin/mvn clean verify -DskipTests org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=catalog-service-java -Dsonar.projectName=catalog-service-java"
      }
    }
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar-token'
  }

    stage('inventory-service (.NET)') {
    dir('services/inventory-service') {
      withSonarQubeEnv() {
        sh 'export PATH="$PATH:/var/lib/jenkins/.dotnet/tools" && dotnet sonarscanner begin /k:"shop-inventory-service" /d:sonar.host.url=$SONAR_HOST_URL /d:sonar.token=$SONAR_AUTH_TOKEN'
        sh 'dotnet build'
        sh 'export PATH="$PATH:/var/lib/jenkins/.dotnet/tools" && dotnet sonarscanner end /d:sonar.token=$SONAR_AUTH_TOKEN'
      }
    }
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar-token'
  }

    stage('shipping-service (Python)') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=shop-shipping-service -Dsonar.sources=services/<real-shipping-folder>"
    }
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar-token'
  }

  stage('order-service (Python)') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=shop-order-service -Dsonar.sources=services/<real-order-folder>"
    }
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar-token'
  }
}













  
