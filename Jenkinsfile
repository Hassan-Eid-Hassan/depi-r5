pipeline {
    agent {
        label "agent-01"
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
        stage("Build Java App Image"){
            steps{
                sh "docker build -t hassaneid/depi-java:${GIT_COMMIT} ."
            }
        }
        stage("Push Java App Image"){
            steps{
                withCredentials([string(credentialsId: 'docker-username', variable: 'docker-username'), string(credentialsId: 'docker-password', variable: 'docker-password')]) {
                    sh '''
                        docker login -u ${docker-username} -p ${docker-password}
                        docker push hassaneid/depi-java:${GIT_COMMIT}
                    '''
                }
            }
        }
    }
}
