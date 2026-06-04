pipeline {
    agent {
        node {
            label 'Agent-1'
        }
    }
    environment {
        COURSE = "Jenkins for Beginners"
    }
    options{
        timeout(time: 10, unit: 'SECONDS')
        disableConcurrentBuilds()
    }
   
    //this is build sectiondcdc
    stages {
        stage('Build') {
            steps {
                script{
                    
                }
            }
        }
        stage('Test') {
            steps {
                script{
                    sh """
                    echo "Building the project..."
                    """
                }
            }
        }
        stage('Deploy') {
            //     input {
            //     message "Should we continue?"
            //     ok "Yes, we should."
            //     submitter "alice,bob"
            //     parameters {
            //         string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'Who should I say hello to?')
            //     }
            // }
            when { 
                expression { "$params.DEPLOY" == "true" }
                 }
            steps {
                script{
                    sh """
                    echo "Building the project..."
                    """
                }
            }
        }
    }
    post{
        always {
            echo 'This will always run'
            cleanWs()
        }
        success {
            echo 'This will run only if the build succeeds'
        }
        failure {
            echo 'This will run only if the build fails'
        }
        aborted {
            echo 'This will run only if the build is aborted'
        }
    }
}