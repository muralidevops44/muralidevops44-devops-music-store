node {
  stage('SCM') {
    checkout scm
  }

  stage('SonarQube Analysis') {
    def scannerHome = tool 'SonarScanner';

    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=api-gateway -Dsonar.projectName=api-gateway -Dsonar.sources=api-gateway"
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=cart-service-nodejs -Dsonar.projectName=cart-service-nodejs -Dsonar.sources=cart-service"
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=frontend-nodejs -Dsonar.projectName=frontend-nodejs -Dsonar.sources=frontend"
    }
  }
}
