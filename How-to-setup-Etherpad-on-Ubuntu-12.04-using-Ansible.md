This guide assumes that you are trying to install Etherpad Lite on a server running Ubuntu 12.04 LTS where you have SSH access.

- [Install Ansible](http://docs.ansible.com/intro_getting_started.html) on your local machine.
- [Setup a SSH key pair](https://help.github.com/articles/generating-ssh-keys#step-2-generate-a-new-ssh-key) if you don't already have one
- copy your public key to the remote host: ex. `ssh-copy-id -i ~/.ssh/id_rsa.pub user@host.org`
- copy [these](https://github.com/p2pu/marvin/tree/ea9c252019d8645bc9ba91583cc42cf194e7a9fe/etherpad-lite-install) files to a directory on your local machine
- add the DNS for your server to your inventory.ini
- run the playbook: `ansible-playbook install.yml --extra-vars='host=pad_server user=username' -i inventory.ini`
- sit back and relax :)