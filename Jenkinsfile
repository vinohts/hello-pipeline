pipeline {
    agent any

    parameters {
        string(name: 'USER_NAME', defaultValue: 'VinothKumar', description: 'Vinoth Kumar')
    }

    stages {
        stage('Checkout') {
            steps {
                // Automatically check out your Git repo
                checkout scm
            }
        }

        stage('Run PowerShell Hello') {
            steps {
                powershell '''
                    Write-Output "=== Starting Hello World Build ==="
                    Set-Location "$env:WORKSPACE"
                    Write-Output "Current directory: $PWD"
                    Write-Output "Files in workspace:"
                    Get-ChildItem
                    Write-Output "Running hello.ps1 for user: $env:USER_NAME"
                    powershell -ExecutionPolicy Bypass -Command "& '.\\hello.ps1' $env:USER_NAME"
                    Write-Output "=== Build Finished Successfully ==="
                '''
            }
        }
    }
    post {
        success {
            echo "✅ Pipeline completed successfully."
        }
        failure {
            echo "❌ Pipeline failed."
        }
    }
}
