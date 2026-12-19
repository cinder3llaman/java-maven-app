Jenkins → Ansible pipeline: troubleshooting notes
The architecture

Jenkins (runs the pipeline) → SSH → Ansible server (control node, runs the playbook) → SSH → target host (here, the Ansible server itself).

Each arrow is a separate connection with its own key and user. Most failures came from one of them.

The issues, in the order I hit them
#	Symptom	Cause	Fix
1	scp: dest open ... ssh-key.pem: Permission denied	The copied key is read-only, so the next copy can't overwrite it	Fix: rm -f the file first, then scp, then chmod 400
2	Permission denied (publickey) on the rm -f	That command ran outside sshagent, so it had no key	Fix: Add -i $keyfile to ssh/scp, or keep them inside sshagent
3	A duplicate block in the Jenkinsfile	The same ssh/scp commands appeared in both stages	Fix: Keep the key copy in stage 1 only
4	Build SUCCESS, but skipping: no hosts matched	Ansible exits 0 when no hosts match	Fix: Always read the PLAY RECAP, not just the build colour
5	Invalid host pattern '---'	The aws_ec2 plugin wasn't enabled, so the ini parser read the YAML	Fix: Put enable_plugins = aws_ec2 under [inventory], not [defaults]
6	Unable to parse config file: ~/.aws/credentials	No [default] header	Fix: sed -i '1i [default]', and chown -R ubuntu:ubuntu ~/.aws
7	--graph shows an empty @aws_ec2	The inventory filter tag:Name: dev* matched nothing	Fix: Filter on the real Name tag (ansible)
8	No inventory was parsed when testing	Ran from ~ instead of ~/ansible, so no ansible.cfg was found	Fix: cd /home/ubuntu/ansible first
9	UNREACHABLE on Jenkins and a third host	hosts: all plus an inventory that returned every instance	Fix: Narrow the filter to one instance
10	Could not detect which major revision of dnf	yum/dnf module on Ubuntu	Fix: Use ansible.builtin.apt and docker.io

Debug order for next time
1.Read the Jenkins console from the failing line up, not the stack trace at the bottom. BadExitStatusException just means the command failed.
2.Check the PLAY RECAP. ok/changed with failed=0 is a real success. "skipping: no hosts matched" is not.
3.Reproduce on the Ansible server by hand, from the same directory the pipeline uses:
bash
cd /home/ubuntu/ansible
ansible-inventory --graph    # does it find hosts?
ansible all -m ping          # can it connect?
4.Check the OS before choosing modules: Ubuntu uses apt, Amazon Linux uses yum/dnf.
5.Confirm Jenkins is building the commit you pushed. The console header shows the hash. An unpushed edit changes nothing.

Quick rules
-The pipeline copies files to the server, so server-side edits get overwritten on the next build. Fix things in Git.
-Which key is for which hop? Jenkins → Ansible server uses ansible-server-key. Ansible server → target uses /home/ubuntu/ssh-key.pem.
-ansible.cfg remote_user has to match the target's OS: ubuntu or ec2-user.
-Never paste real keys or secrets into chat, notes or online clipboards.

What a working build looks like

ok=4 changed=2 unreachable=0 failed=0, then docker --version, groups ubuntu and docker run hello-world all working. A second run should show changed=0.

Still to do
Replace the access keys in ~/.aws/credentials with an IAM role.
Launch a separate target instance and use ec2-user plus a second key credential.
Remove the keyed_groups entry with key: tags to clear the reserved-name warning.

I can put this into a Word doc or Markdown file if you'd like to keep it somewhere.
