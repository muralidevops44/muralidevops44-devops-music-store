node {
  stage('SCM') {
    checkout scm
  }

  def scannerHome = tool 'SonarScanner'

  stage('api-gateway') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=api-gateway"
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
}
