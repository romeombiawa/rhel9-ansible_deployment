Ansible is one of the most automation used in tasks automations. its deployment and configuration can be extremely difficult.
In this repository, you will find a project that describes and performs steps by steps the ansible master server configuration as well as ansible slaves configuration.
In the first time, we have used subscription-manager to install the ansible software on our rhel9 ansible master server.
In the second time, we have created our directory project and the inventory file. In the same way, we have also create our inventory file.
In the third time, we have configured boths files. In addition, we have created user ansible with a specific uid and have gave him full privileges in the ansible master server as well as in all slaves.
In the fourth time, as user ansible, we have imported the ssh key and have copied it to all ansible slaves as well in the ansible master server.
In the fifth time, we have verified the communication among all servers by pinging the slaves as well as the master server.
Finally we have ran a few Ad hoc commands to make sure ansible was successfully deployed and configured in this project.
