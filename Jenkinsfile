libraries {
  lib('depi@main')
}

properties([
    buildDiscarder(logRotator(artifactDaysToKeepStr: '', artifactNumToKeepStr: '', daysToKeepStr: '5', numToKeepStr: '10')),
    disableConcurrentBuilds(),
    disableResume(),
    parameters([string(defaultValue: 'false', name: 'SKIP_TEST', trim: true)]),
    pipelineTriggers([githubPush()])
])

pipeline {
    agent {
        label "agent-01"
    }

    tools {
        maven 'maven-3-5-4'
    }
    environment {
        dockerUsername = credentials("docker-username")
        dockerPassword = credentials("docker-password")
    }

    stages{
        stage("Build Java App"){
            steps{
                script{
                    def maven = new edu.depi.maven()
                    maven.mvnCommand("package install -Dskip=test")
                }
            }
        }
        stage("Test Java App"){
            steps{
                parallel(
                    mavenUnitTest: {
                        script{
                            def maven = new edu.depi.maven()
                            maven.mvnCommand("test")
                        }
                    },
                    trivyScan: {
                        echo "This is trivy scan"
                    },
                    notExistCommand: {
                        catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                            sh "echo 'not exist command'"
                        }
                    }
                )
            }
        }
        stage("Artifact Java App"){
            steps{
                archiveArtifacts artifacts: '**/*.jar'
            }
        }
        stage("Build Java App Image"){
            steps{
                script{
                    def docker = new edu.depi.docker()
                    docker.dockerBuild("hassaneid/depi-java", "${BUILD_NUMBER}")
                }
            }
        }
        stage("Push Java App Image"){
            steps{
                script{
                    def docker = new edu.depi.docker()
                    docker.dockerLogin("${dockerUsername}", "${dockerPassword}")
                    docker.dockerPush("hassaneid/depi-java", "${BUILD_NUMBER}")
                }
            }
        }
    }
}

