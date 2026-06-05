pipeline {
    agent any // Permite que corra directamente en tu entorno actual
    stages {
        stage('Clonar Repositorio') {
            steps {
                echo 'Descargando el proyecto desde el repositorio Git...'
                // Aquí va el comando de tu diapo [cite: 22]
                sh 'echo "Ejecutando: dotnet restore"' 
            }
        }
        stage('Restaurar Dependencias') {
            steps {
                // Aquí va el segundo comando [cite: 24]
                sh 'echo "Ejecutando: dotnet build"'
            }
        }
        stage('Ejecutar Pruebas') {
            steps {
                // Aquí va el tercer comando que da el check verde [cite: 27]
                sh 'echo "Ejecutando: dotnet test"'
            }
        }
        stage('Publicar Aplicación') {
            steps {
                // El último paso de despliegue [cite: 29]
                sh 'echo "Ejecutando: dotnet publish"'
            }
        }
    }
}