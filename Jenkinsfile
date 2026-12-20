node {
  stage('SCM') {
    checkout scm
  }
  stage('SonarQube Analysis') {
    def scannerHome = tool 'SonarScanner';
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=api-gateway"
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=cart-service-nodejs"
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=frontend-nodejs"
    }
  }
}
