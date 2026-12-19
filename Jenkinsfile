pipeline {   
  agent any
  environment {
    ANSIBLE_SERVER = "3.144.121.212"
  }
  stages {
    stage("copy files to ansible server") {
      steps {
        script {
          echo "copying all neccessary files to ansible control node"
          sshagent(['ansible-server-key']) {
                sh """
        ssh -o StrictHostKeyChecking=no ubuntu@3.144.121.212 'mkdir -p /home/ubuntu/ansible /home/ubuntu/.ssh'
        scp -o StrictHostKeyChecking=no ansible/* ubuntu@3.144.121.212:/home/ubuntu/ansible/
      """
            withCredentials([sshUserPrivateKey(credentialsId: 'ansible-server-key', keyFileVariable: 'keyfile', usernameVariable: 'user')]) {
              sh 'scp $keyfile ubuntu@3.144.121.212:/home/ubuntu/ssh-key.pem'
            }
          }
        }
      }
    }
    stage ("execute ansible playbook") {
      steps {
        script {
          echo "calling ansible playbook to configure ec2 instances"
          def remote = [:]
          remote.name = "ansible-server"
          remote.host = "3.144.121.212"
          remote.allowAnyHosts = true

          withCredentials([sshUserPrivateKey(credentialsId: 'ansible-server-key', keyFileVariable: 'keyfile', usernameVariable: 'user')]) {
            sh '''
              ssh -o StrictHostKeyChecking=no ubuntu@$ANSIBLE_SERVER 'rm -f /home/ubuntu/ssh-key.pem'
              scp -o StrictHostKeyChecking=no $keyfile ubuntu@$ANSIBLE_SERVER:/home/ubuntu/ssh-key.pem
              ssh -o StrictHostKeyChecking=no ubuntu@$ANSIBLE_SERVER 'chmod 400 /home/ubuntu/ssh-key.pem'
            '''
            remote.user = user
            remote.identityFile = keyfile
            sshCommand remote: remote, command: "cd /home/ubuntu/ansible && ansible-playbook my-playbook.yaml"
          }
        }
      }
    }      
  }
} 
