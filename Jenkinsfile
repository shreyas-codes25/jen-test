pipeline {

    agent any

    environment {

        WL_HOME='/u01/oracle/wls'
        APP_NAME='helloworld'
        ADMIN_URL='t3://172.31.10.100:7001'
    }

    stages {

        stage('Checkout') {

            steps {

                git branch: 'main',
                    credentialsId: 'github-creds',
                    url: 'https://github.com/company/helloworld-deploy.git'
            }
        }

        stage('Deploy WAR') {

            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: 'weblogic-creds',
                        usernameVariable: 'WL_USER',
                        passwordVariable: 'WL_PASS'
                    )
                ]) {

                    sh """
                    ${WL_HOME}/common/bin/wlst.sh <<EOF

connect(
'${WL_USER}',
'${WL_PASS}',
'${ADMIN_URL}'
)

try:
    undeploy('${APP_NAME}')
except:
    pass

deploy(
'${APP_NAME}',
'${WORKSPACE}/helloworld.war',
targets='AdminServer'
)

disconnect()
exit()

EOF
                    """
                }
            }
        }
    }
}
