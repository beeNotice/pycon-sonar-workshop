pipeline {
    agent any

    environment {
        scannerHome = tool 'SonarScanner' // Must match the name of an actual SonarQube Scanner installations (Tools)
    }

    stages {
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube Cloud - beeNotice') { // Must match the name of an actual SonarQube servers installation (System)
                    sh '''
                        if [ -n "$CHANGE_ID" ]; then
                            "$scannerHome/bin/sonar-scanner" \
                              -Dsonar.pullrequest.key=$CHANGE_ID \
                              -Dsonar.pullrequest.branch=$CHANGE_BRANCH \
                              -Dsonar.pullrequest.base=$CHANGE_TARGET
                        else
                            "$scannerHome/bin/sonar-scanner" \
                              -Dsonar.branch.name=$BRANCH_NAME
                        fi
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
    }
}
