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
    def dotnetScanner = tool 'SonarScanner for .NET'
    dir('services/inventory-service') {
      withSonarQubeEnv() {
        sh "dotnet ${dotnetScanner}/SonarScanner.MSBuild.dll begin /k:\"shop-inventory-service\""
        sh "dotnet build"
        sh "dotnet ${dotnetScanner}/SonarScanner.MSBuild.dll end"
      }
    }
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar-token'
  }

  stage('python-service') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=python-service -Dsonar.sources=services/python-service"
    }
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar-token'
  }
}
