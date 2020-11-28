From Udemy course Ansible for Absolute Beginners - Mumshad Mannambeth

Ansible is Agentless as it needs not additional softwares in the remote machines

Ansible inventroy file default /etc/ansible/hosts

host1
host2
host3

or 

[mail]
host1
host2
 
or 
[db]
host1
host2

#if u want to remote login define like below   ssh for linux / winrm for windows
web ansible_host=server1.company.com ansible_connection=ssh
db ansible_host=server2.company.com ansible_connection=winrm
mail ansible_host=server3.company.com ansible_connection=ssh


#if no remote login required
localhost ansible_connection=localhost

Inventory Parameters:

ansible_connection - ssh/winrm/localhost
ansible_port - 22/5986
ansible_user - root/adminstrator
ansible_ssh_pass password