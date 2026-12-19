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
        ssh -o StrictHostKeyChecking=no ubuntu@${ANSIBLE_SERVER} 'mkdir -p /home/ubuntu/ansible /home/ubuntu/.ssh'
        scp -o StrictHostKeyChecking=no ansible/* ubuntu@3.144.121.212:/home/ubuntu/ansible/
      """
            withCredentials([sshUserPrivateKey(credentialsId: 'ansible-server-key', keyFileVariable: 'keyfile', usernameVariable: 'user')]) {
              sh '''
               ssh -i $keyfile -o StrictHostKeyChecking=no ubuntu@3.144.121.212 'rm -f /home/ubuntu/ssh-key.pem'
               scp -i $keyfile -o StrictHostKeyChecking=no $keyfile ubuntu@3.144.121.212:/home/ubuntu/ssh-key.pem
               ssh -i $keyfile -o StrictHostKeyChecking=no ubuntu@3.144.121.212 'chmod 400 /home/ubuntu/ssh-key.pem'
              '''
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
          remote.host = ANSIBLE_SERVER
          remote.allowAnyHosts = true

          withCredentials([sshUserPrivateKey(credentialsId: 'ansible-server-key', keyFileVariable: 'keyfile', usernameVariable: 'user')]) {
            remote.user = user
            remote.identityFile = keyfile
            sshCommand remote: remote, command: "cd /home/ubuntu/ansible && ansible-playbook my-playbook.yaml"
          }
        }
      }
    }      
  }
} 
