node {
  stage('SCM') {
    checkout scm
  }
  stage('SonarQube Analysis') {
    def scannerHome = tool 'SonarScanner';
    withSonarQubeEnv(mysonar) {
      sh "${scannerHome}/bin/sonar-scanner"
    }
  }
}
