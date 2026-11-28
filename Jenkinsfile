pipeline {
    agent {
        labels "agent-01"
    }

    tools {
        jdk 'jdk-11'
        maven 'mave-3-5-4'
    }

    stages{
        stage("Build Java App"){
            steps{
                sh "mvn package install -Dskip=test"
            }
        }
        stage("Test Java App"){
            steps{
                sh "mvn test"
            }
        }
        stage("Artifact Java App"){
            steps{
                archiveArtifacts artifacts: '**/*.jar'
            }
        }
    }

}