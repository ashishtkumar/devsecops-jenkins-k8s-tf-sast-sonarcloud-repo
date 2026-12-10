pipeline {
  agent any
  tools { 
        maven 'Maven_3_9_9'  
    }
   stages{
    stage('CompileandRunSonarAnalysis') {
            steps {	
                withCredentials([string(credentialsId: 'sonarcloud-token', variable: 'SONAR_TOKEN')]) {
                    sh 'mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=sreprod -Dsonar.organization=sreprod -Dsonar.host.url=https://sonarcloud.io'
                }
		}
      } 
   }
}
