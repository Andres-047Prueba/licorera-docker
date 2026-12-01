pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 20, unit: 'MINUTES')
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    // Jenkins consulta GitHub cada ~2 minutos y construye solo si hay commits nuevos
    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        // Proyecto de Compose propio para no mezclarse con el que corre en el equipo
        COMPOSE = 'docker compose -p licorera_ci -f docker-compose.yml -f docker-compose.ci.yml'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    // Etiqueta de las imagenes: numero de build + commit (por ejemplo 8-a1b2c3d)
                    env.GIT_SHORT = sh(returnStdout: true, script: 'git rev-parse --short HEAD').trim()
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.GIT_SHORT}"
                }
                sh 'git log -1 --pretty=format:"Commit: %h | Autor: %an | Mensaje: %s"'
                echo "Etiqueta de las imagenes de este build: ${env.IMAGE_TAG}"
            }
        }

        stage('Build') {
            steps {
                // Las contrasenas viven en las credenciales de Jenkins
                withCredentials([file(credentialsId: 'licorera-env', variable: 'ENV_FILE')]) {
                    sh 'cp "$ENV_FILE" .env'
                }
                sh 'docker version --format "Docker cliente {{.Client.Version}} / servidor {{.Server.Version}}"'
                sh '$COMPOSE config --quiet'
                sh '$COMPOSE build'
                // Falla si alguna imagen no quedo etiquetada con el numero de build y el commit
                sh 'docker image inspect licorera_ci-web:$IMAGE_TAG licorera-db-ci:$IMAGE_TAG > /dev/null'
                sh 'docker images --filter "reference=licorera*"'
                sh 'docker images --filter "reference=licorera*" --format "{{.Repository}}:{{.Tag}} {{.ID}} {{.Size}}" > imagenes.txt'
            }
        }

        stage('Test') {
            steps {
                sh '$COMPOSE up -d --wait --wait-timeout 180'
                sh '$COMPOSE ps'
                sh 'bash tests/test_comunicacion.sh'
            }
        }
    }

    post {
        always {
            sh '$COMPOSE logs --no-color > compose.log 2>&1 || true'
            archiveArtifacts artifacts: 'compose.log, imagenes.txt', allowEmptyArchive: true
            sh '$COMPOSE down -v --remove-orphans || true'
            sh 'rm -f .env'
        }
        success {
            echo "Build EXITOSO: imagenes licorera_ci-web:${env.IMAGE_TAG} y licorera-db-ci:${env.IMAGE_TAG} construidas; web y db se comunican por el nombre del servicio."
        }
        failure {
            echo 'Build FALLIDO: revisa la etapa en rojo y el archivo compose.log.'
        }
    }
}
