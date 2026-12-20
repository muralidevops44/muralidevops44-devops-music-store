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
  }
  stage("Quality Gates"){
            steps{
                waitForQualityGate abortPipeline: true, credentialsId: 'sonar-token'
            }
        }

  stage('cart-service') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=cart-service-nodejs"
    }
  }

  stage('frontend') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=frontend-nodejs"
    }
  }

  stage('catalog-service (Java)') {
    dir('services/catalog-service') {
      withSonarQubeEnv() {
        sh "${mvn}/bin/mvn clean verify -DskipTests org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=catalog-service-java -Dsonar.projectName=catalog-service-java"
      }
    }
  }
}
