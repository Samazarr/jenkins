pipeline {
  agent any
  triggers {
        githubPush()
    }
  stages {
    stage('test_connexion_github') {
      steps {
        git branch: 'main',
            url: 'https://github.com/Samazarr/jenkins.git'

        sh '''
          ls
          cat test_synch
        '''
      }
    }
  }
}
