pipeline {
    agent any
    tools {
        jdk 'Java'
    }

    environment {
        JAVA_HOME = tool 'Java'
    }
    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/por314ug/app-java-1.git', branch: 'main'
            }
        }

        stage('Compile') {
            steps {
                sh 'mkdir -p build/classes'
                sh '"$JAVA_HOME/bin/javac" -d build/classes Main.java'
            }
        }

        stage('Prepare Manifest') {
            steps {
                sh 'printf "Main-Class: Main\\n" > build/classes/MANIFEST.MF'
            }
        }

        stage('Package') {
            steps {
                sh 'mkdir -p build/jar'
                sh 'cd build/classes && "$JAVA_HOME/bin/jar" cvmf MANIFEST.MF ../jar/MyApplication.jar *'
            }
        }

        stage('Run') {
            steps {
                sh '"$JAVA_HOME/bin/java" -jar build/jar/MyApplication.jar'
            }
        }
    }
}
