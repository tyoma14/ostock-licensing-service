node {
    stage('Preparation') {
        checkout scm
    }
    stage('Build') {
        sh "mvn -Dmaven.test.failure.ignore clean package"
    }
    stage('Build image') {
        sh "docker build -t zheltyshevas/licensingservice:latest ."
    }
    stage('Push image') {
        sh "docker push zheltyshevas/licensingservice:latest"
    }
    stage('Kubernetes deploy') {
        withKubeConfig([credentialsId: 'minikube-jenkins-robot', serverUrl: 'https://minikube:8443']) {
            sh 'kubectl apply -f licensingservice-deployment.yaml,licensingservice-service.yaml'
        }
    }
}