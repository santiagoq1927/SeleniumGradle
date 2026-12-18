pipeline{
    agent any
    tools{
        gradle "Gradle"
    }
    stages{
        stage("Clean task"){
            steps{
                git 'https://github.com/santiagoq1927/SeleniumGradle.git'
                sh 'gradle clean'
            }
        }
        stage('Print thinks'){
            steps{
                eco "Other stage"
            }
        }
    }
}