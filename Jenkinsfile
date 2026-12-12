pipeline {
    agent any

    tools {
        // uzywamy JDK skonfigurowanego w Jenkinsie (Tools) do kompilacji kodu Java
        jdk 'Java 21'
    }

    environment {
        JAVA_HOME = tool 'Java'
    }

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/nataliaskiba-2001-maker/app-java.git', branch: 'main'
            }
        }
        stage('Compile') {
            steps {
                bat 'if not exist build\\classes mkdir build\\classes'
                bat '"%JAVA_HOME%\\bin\\javac" -d build\\classes Main.java'
            }
        }
        stage('Prepare Manifest') {
            steps {
                writeFile file: 'build/classes/MANIFEST.MF', text: 'Main-Class: Main\n'
            }
        }
        stage('Package') {
            steps {
                bat 'if not exist build\\jar mkdir build\\jar'
                bat '"%JAVA_HOME%\\bin\\jar" cfm build\\jar\\MyApplication.jar build\\classes\\MANIFEST.MF -C build\\classes .'
            }
        }
        stage('Run') {
            steps {
                bat '"%JAVA_HOME%\\bin\\java" -jar build\\jar\\MyApplication.jar'
            }
        }
    }
}
