pipeline {
  agent any

  environment {
    // 4) Required environment variables
    DIRECTORY_PATH         = 'C:/projects/my-app'   // ← change to your actual code path
    TESTING_ENVIRONMENT    = 'staging'              // ← change to your test env name
    PRODUCTION_ENVIRONMENT = 'Jed Ferlazzo'         // ← your name, per requirement
  }

  stages {
    // 3a) Build
    stage('Build') {
      steps {
        echo "Fetch the source code from the directory path specified by the environment variable"
        echo "Directory path in use: ${env.DIRECTORY_PATH}"
        echo "Compile the code and generate any necessary artefacts"
      }
    }

    // 3b) Test
    stage('Test') {
      steps {
        echo "Unit tests"
        echo "Integration tests"
      }
    }

    // 3c) Code Quality Check
    stage('Code Quality Check') {
      steps {
        echo "Check the quality of the code"
      }
    }

    // 3d) Deploy (testing)
    stage('Deploy') {
      steps {
        echo "Deploy the application to a testing environment specified by the environment variable"
        echo "Testing environment: ${env.TESTING_ENVIRONMENT}"
      }
    }

    // 3e) Approval (simulated)
    stage('Approval') {
      steps {
        echo "Waiting 10 seconds to simulate manual approval..."
        sleep time: 10, unit: 'SECONDS'
      }
    }

    // 3f) Deploy to Production
    stage('Deploy to Production') {
      steps {
        echo "Deploying to production environment: ${env.PRODUCTION_ENVIRONMENT}"
      }
    }
  }
}
