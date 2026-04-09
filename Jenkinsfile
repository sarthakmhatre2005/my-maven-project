// Declarative Pipeline for Jenkins
pipeline {
    // Run on any available agent
    agent any
    
    // Configure tools
    tools {
        // Use Maven tool configured in Jenkins (named 'Maven')
        maven 'Maven'
    }
    
    // Define pipeline stages
    stages {
        // Stage 1: Clone repository
        stage('Clone') {
            steps {
                // Placeholder for GitHub repository cloning
                // In a real pipeline, this would be: checkout scm
                // Or: git 'https://github.com/username/maven-jenkins-demo.git'
                echo 'Cloning repository from GitHub...'
            }
        }
        
        // Stage 2: Build the project
        stage('Build') {
            steps {
                // Clean and compile using Maven
                // Use 'bat' for Windows compatibility
                bat 'mvn clean compile'
            }
        }
        
        // Stage 3: Run tests
        stage('Test') {
            steps {
                // Execute unit tests
                bat 'mvn test'
            }
        }
        
        // Stage 4: Package the application
        stage('Package') {
            steps {
                // Create JAR package
                bat 'mvn package'
            }
        }
    }
}