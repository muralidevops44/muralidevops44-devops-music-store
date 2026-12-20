node {
  stage('SCM') {
    checkout scm
  }
  def scannerHome = tool 'SonarScanner'
  def mvn = tool 'mymaven'
  stage('Frontend-(Nodejs)') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=frontend-nodejs -Dsonar.sources=services/frontend"
    }
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar-token'
  }
  stage('Api-Gateway-(Node.js)') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=api-gateway-nodejs -Dsonar.sources=services/api-gateway"
    }
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar-token'
  }
  stage('catalog-service (Java)') {
    dir('services/catalog-service') {
      withSonarQubeEnv() {
        sh "${mvn}/bin/mvn clean verify -DskipTests org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=Catalog-Service--java- -Dsonar.projectName=catalog-service-java"
      }
    }
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar-token'
  }
  stage('SonarQube Analysis') {
      stage('SonarQube Analysis') {
    def scannerHome = tool 'SonarScanner for .NET'
    withSonarQubeEnv() {
      sh "dotnet ${scannerHome}/SonarScanner.MSBuild.dll begin /k:\"Shop-Inventory-Service-.NET-\""
      sh "dotnet build"
      sh "dotnet ${scannerHome}/SonarScanner.MSBuild.dll end"
    }
  }
  }
}
