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
}
