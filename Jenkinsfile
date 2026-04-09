pipeline {     
agent any  
tools {  
        maven 'Maven'  
    }  

    stages {  
        stage('Clone') {             
steps {  
                git 'https://github.com/sarthakmhatre2005/my-maven-project'
            }  
        }  

        stage('Build') {  
            steps {  
                bat 'mvn clean compile'  
            }  
        }  

        stage('Test') {             
steps {  
                bat 'mvn test'  
            }  
        }  

        stage('Package') {             
steps {  
                bat 'mvn package'  
            }  
        }  
    }  
} 