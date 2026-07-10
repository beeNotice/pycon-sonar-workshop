pipeline {
    agent any

    tools {
        nodejs 'NodeJS'
    }

    environment {
        scannerHome = tool 'SonarScanner'
    }

    stages {
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube Cloud - beeNotice') {
                    sh '''
                        if [ -n "$CHANGE_ID" ]; then
                            "$scannerHome/bin/sonar-scanner" \
                              -Dsonar.nodejs.executable="$NODEJS_HOME/bin/node" \
                              -Dsonar.pullrequest.key=$CHANGE_ID \
                              -Dsonar.pullrequest.branch=$CHANGE_BRANCH \
                              -Dsonar.pullrequest.base=$CHANGE_TARGET
                        else
                            "$scannerHome/bin/sonar-scanner" \
                              -Dsonar.nodejs.executable="$NODEJS_HOME/bin/node" \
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
