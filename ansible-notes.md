# Ansible Notes

## Table of Contents
- [Ansible Notes](#ansible-notes)
  - [Table of Contents](#table-of-contents)
  - [What is Ansible?](#what-is-ansible)
  - [How Ansible Works? - Its architecture](#how-ansible-works---its-architecture)
    - [Playbooks](#playbooks)
  - [Ansible Tower](#ansible-tower)
  - [Ansible vs Puppet and Chef](#ansible-vs-puppet-and-chef)
  - [Ansible ad hoc commands](#ansible-ad-hoc-commands)
  - [Managing host key checking \& SSH keys](#managing-host-key-checking--ssh-keys)
  - [Running our first playbook](#running-our-first-playbook)
  - [Ansible Galaxy \& Ansible Collections](#ansible-galaxy--ansible-collections)
  - [Ansible Namespace](#ansible-namespace)
  - [Sample play for a nodejs application deployment](#sample-play-for-a-nodejs-application-deployment)
  - [Creating a user \& using it](#creating-a-user--using-it)
  - [Variables in Ansible](#variables-in-ansible)
    - [Different ways to define variables in Ansible:](#different-ways-to-define-variables-in-ansible)
  - [Using find module in Ansible](#using-find-module-in-ansible)
  - [Stat module in Ansible](#stat-module-in-ansible)
  - [Conditionals in Ansible](#conditionals-in-ansible)
  - [Creating user \& group and assigning permissions](#creating-user--group-and-assigning-permissions)
  - [Editing files using Ansible](#editing-files-using-ansible)
    - [Using block directive](#using-block-directive)
    - [Using lineinfile module](#using-lineinfile-module)
  - [Using wait\_for module](#using-wait_for-module)
  - [Adding a group to a user](#adding-a-group-to-a-user)
  - [Using docker module in Ansible](#using-docker-module-in-ansible)
    - [Using docker compose to deploy a multi-container application](#using-docker-compose-to-deploy-a-multi-container-application)
  - [Running ansible playbook through Terraform](#running-ansible-playbook-through-terraform)
  - [Dynamic Inventory in Ansible](#dynamic-inventory-in-ansible)
  - [Deploying application into aws eks cluster](#deploying-application-into-aws-eks-cluster)
  - [Creating dedicated control node for ansible](#creating-dedicated-control-node-for-ansible)
    - [Things to install for setup of control node:](#things-to-install-for-setup-of-control-node)
  - [Roles](#roles)


## What is Ansible?
- Its an automation tool that helps us automate IT tasks like following:
  - Deploying application to an array of complex servers.
  - Updating docker image version on multiple servers. - which contains multiple steps.
  - Tasks like - Updates, Backups, System Reboots, creating user, assigning groups, etc.
- So in normal scenario we would have to ssh into each server and run commands manually, and we've to each time do these steps whenever required, which is very time consuming and error prone. So now Ansible comes into picture and helps in 4 different ways:
  1. Execute tasks from your own machine - instead of SSHing into all remote servers.
  2. Configuration/ Installation/Deployment steps in a single YAML File
  3. Re-use same file multiple times and for different environments
  4. More reliable and less likely for errors
  5. Also it is agentless - so no need to install any agent on remote servers, it uses SSH to connect to remote servers and execute tasks.
     - So with this we have no deployment effort in beginning, and no upgrade effort.

## How Ansible Works? - Its architecture
- Ansible works with Modules - each task you wanna do there is a module for that. Those specific tasks will be like Creating Cloud Instance, Installing Nginx etc. and ansible already has tons of modules for different tasks. So we just need to call those modules in our YAML file and pass the required parameters to it.

- Most important thing is that Ansible uses YAMl - which means it doesn't require to learn any specific programming language.
Example of a jenkins module in Ansible:
```yaml
# Create a jenkins job using basic authentication
- jenkins_job:
    config: "{{ lookup('file', 'templates/test.xml') }}"
    name: test
    password: admin
    url: http://localhost:8080
    user: admin

# Delete a jenkins job using the token
- jenkins_job:
    name: test
    token: asdfasfasfasdfasdfadfasfasdfasdfc
    state: absent
    url: http://localhost:8080
    user: admin
```

Example of a docker module in Ansible which creates & starts a container, and apply configuration to it:
```yaml
- name: Create a data container
  docker_container:
    name: mydata
    image: busybox
    volumes:
      - /data

- name: Start a container with a command
  docker_container:
    name: sleepy
    image: ubuntu:14.04
    command: ["sleep", "infinity"]

- name: Add container to networks
  docker_container:
    name: sleepy
    networks:
      - name: TestingNet
        ipv4_address: 172.1.1.18
        links:
          - sleeper
      - name: TestingNet2
        ipv4_address: 172.1.10.20
```

### Playbooks

- Playbooks are multiple modules group together in a sequence of tasks, which can be executed in a single run. It is a YAML file which contains multiple plays, and each play contains multiple tasks. Each task is a module with its parameters.


- **Task** - We have one module inside each task.
- **Tasks** - A list of tasks which are executed in a sequence.
- **Play** - A play has a list of tasks, and it is executed on a group of hosts. Each play can have its own variables.
- **Playbook** - A playbook is a YAML file that contains one or more plays. So a playbook describes:
  - How and in which order,
  - At what time and where (on which machines)
  - What (the modules) should be executed.
  - So it orchestrates the module execution.

Example of a task below:
```yaml
- name: Rename table, set owner and truncate it
  hosts: databases
  remote_user: root
  vars:
    tablename: foo
    tableowner: someuser

  tasks:
    - name: Rename table {{ tablename }} to bar
      postgresql_table:
        table: "{{ tablename }}"
        rename: bar

    - name: Set owner to someuser
      postgresql_table:
        name: "{{ tablename }}"
        owner: someuser

    - name: Truncate table
      postgresql_table:
        name: "{{ tablename }}"
        truncate: yes
```

> Notes: In above code snippet, `hosts: databases` is a group of hosts defined in the inventory file. Example of hosts file below:
```ini
[databases]
10.24.0.1
10.24.0.2

[webservers]
webl.myserver.com
web2.myserver.com
```

## Ansible Tower
- Ansible Tower is a web-based solution that makes Ansible even easier to use for IT teams of all kinds. It provides a user interface, role-based access control, job scheduling, integrated notifications and graphical inventory management. It also includes a REST API and CLI tools.
![alt text](image.png)
- In this ansible tower you get:
  - UI dashboard from Red Hat
  - Centrally store automation tasks
  - Across teams
  - Configure permissions
  - Manage inventory

## Ansible vs Puppet and Chef
Ansible
- It uses simple YAML
- It is agentless

Puppet and Chef - These are the most popular configuration management tools.
- They use Ruby - which is more difficult to learn.
- Agent installation is needed on the servers.
- Requires managing updates on target servers


## Ansible ad hoc commands
- Ad-hoc commands are not stored for future usage
- A fast way to interact with the desired servers
- `$ ansible [pattern] —m [module] —a " [module options]"`
- [pattern] = targeting hosts and groups
- "all" = default group, which contains every host

- In hosts file we can group servers into groups, and we can also pass parameters to those groups. Example of hosts file below:
```ini
[droplet]
165.232.179.239
139.59.60.204

[droplet:vars]
ansible_ssh_private_key_file=~/.ssh/id_rsa
ansible_user=root
```

- We can also set `ansible_python_interpreter=/usr/bin/python3.9` to specify the python version to be used on the remote server. This is useful when the default python version is not compatible with ansible modules.
Example of this usage below:
```ini
ec2-15-252-165-155.ap-south-1.compute.amazonaws.com ansible_python_interpreter=/usr/bin/python3.9
```

## Managing host key checking & SSH keys
- When we create new servers and we connect them for the very first time using ssh, the hostname of the server is added to the `known_hosts` file on our local machine.

1. So in case where we have **Long lived servers** - we can add the server to known_hosts file once.
- Command to add a new server to known_hosts file is below:
```bash
ssh-keyscan -H <hostname> >> ~/.ssh/known_hosts
```
- And also the server has to have our public key in its `~/.ssh/authorized_keys` file, so that we can connect to it without password. Command to add our public key to the server is below:
```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub <username>@<hostname>
```

2. In case of **Short lived servers** (Every ephermal infrastructure) - we can disable host key checking in ansible by having below content in `ansible.cfg` file:
```ini
[defaults]
host_key_checking = False
```
- **The configuration file**
- Changes can be made and used in a configuration file which will be searched for in the following order:
  - `ANSIBLE_CONFIG` (environment variable if set)
  - `ansible.cfg` (in the current directory)
  - `~/.ansible.cfg` (in the home directory)
  - `/etc/ansible/ansible.cfg`
Ansible will process the above list and use the first file found, all others are ignored.


## Running our first playbook
- We'll create hosts file as we did above, and also a `ansible.cfg` as we did above.
- We'll create a playbook file `playbook.yml` with below content:
```yaml
---
- name: Configure nginx server
  hosts: webserver
  tasks:
  - name: install nginx server
    apt:
      name: nginx
      state: latest
  - name: start nginx server
    service:
      name: nginx
      state: started
```

- So in the output first we se a message "Gathering Facts" which means ansible is gathering information about the remote server, and then it will execute the tasks in the playbook.
- "Gather Facts" Module
  - Is automatically called by playbooks
  - To gather useful variables about remote hosts
  - that can be used in playbooks
  - So Ansible provides many facts about the system, automatically

- Ansible is also idempotent - which means if we run the same playbook multiple times, it will not make any changes to the system if it is already in the desired state. It will only make changes if the system is not in the desired state.

## Ansible Galaxy & Ansible Collections
- Ansible Galaxy is a free site for finding, downloading, and sharing community developed roles. It is a hub for finding and sharing Ansible content.
- Ansible Collections are a distribution format for Ansible content that can include playbooks, roles, modules, and plugins. Collections allow you to package and distribute your Ansible content in a way that is easy to consume and use.
- To list all the collections installed on your system, you can use the command:
```bash
ansible-galaxy collection list
```
- We can also update a collecton using the command:
```bash
ansible-galaxy collection install <collection_name> --upgrade
```

> Note: We can also create our own collection and share it with others. We can also use collections from Ansible Galaxy in our playbooks.

## Ansible Namespace
- Every Module is in this format - `namespace.collection.module_name` - so we can use the module in our playbook using this format. For example, if we want to use the `docker_container` module from the `community.docker` collection, we can use it in our playbook as below:
```yaml
- name: Start a container with a command
  community.docker.docker_container:
    name: sleepy
    image: ubuntu:14.04
    command: ["sleep", "infinity"]
```
- `community.docker.docker_container:` is an example of Fully Qualified Collection Name (FQCN) - which is the full name of the module including the namespace and collection name. This is useful when we have multiple collections with the same module name, so we can specify which collection to use.
- And `ansible.builtin` is the default namespace for all the modules that come with Ansible. So if we don't specify any namespace, it will use the `ansible.builtin` namespace by default.

## Sample play for a nodejs application deployment
```yaml
- name: deploy nodejs app
  hosts: 143.244.141.229
  tasks:
    - name: Copy and unpack the nodejs tar file
      unarchive:
        src: /home/anantluthra/ans-projs/nodejs-app/nodejs-app-1.0.0.tgz
        dest: /root/
    - name: Install dependencies
      community.general.npm:
        path: /root/package/
    - name: Start the application
      command:
        chdir: /root/package/app
        cmd: node server
      async: 1000
      poll: 0
    - name: Confirming application status
      shell: ps aux | grep node
      register: app_status
    - debug: msg={{app_status.stdout_lines}}
```

- First we'll have to install nodejs, and npm on server, after that in this perticular example we're copying a tar file from local machine to remote server, and then unpacking it in `/root/` directory. After that we're installing dependencies using `npm` module, and then starting the application using `command` module. We're also confirming the application status using `shell` module and registering the output in `app_status` variable, which we can use later in the playbook.
- There when we need to see the output of a module, we can use `register` keyword to register the output of a module in a variable, and then we can use that variable later in the playbook.
- Small destinction between `command` and `shell` module is that `command` module is used to run commands on the remote server, and it doesn't support shell features like pipes, redirects, etc. Whereas `shell` module is used to run shell commands on the remote server, and it supports shell features.
- **`command` and `shell` modules aren't idempotent**: so if we run the playbook multiple times, it will restart the application. Therefore we'll have to use conditionals to check if the application is already running or not.

## Creating a user & using it

```yaml
- name: Create new linux user for node application
  hosts: 143.244.141.229
  tasks:
    - name: Create user
      user:
        name: anant
        comment: good admin user
        group: admin

- name: deploy nodejs app
  become: True
  become_user: anant
  hosts: 143.244.141.229
  tasks:
    - name: Copy and unpack the nodejs tar file
      unarchive:
        src: /home/anantluthra/ans-projs/nodejs-app/nodejs-app-1.0.0.tgz
        dest: /home/anant
```

- Above we're creating a new user `anant` and then using that user to deploy the nodejs application.
- By using `become: True` we enable the permission to run the tasks as a different user, and by using `become_user: anant` we specify the user to run the tasks as. So now all the tasks in this play will be executed as the user `anant`.

## Variables in Ansible

There are difference types of variables in Ansible:

1. We can parameterize our playbook by using variables, which can be defined in the playbook itself or in a separate file. Example of defining variables in the playbook itself is below:
```yaml
- name: deploy nodejs app
  hosts: 143.244.141.229
  vars:
    app_name: nodejs-app
    app_version: 1.0.0
    app_tar_file: "{{ app_name }}-{{ app_version }}.tgz"
    app_dest: /home/anant
  tasks:
    - name: Copy and unpack the nodejs tar file
      unarchive:
        src: /home/anantluthra/ans-projs/nodejs-app/{{ app_tar_file }}
        dest: "{{ app_dest }}"
        remote_src: yes
```

> Note: If we only use { } - like app_name: {app_name} - it will throw an error, so we need to put "" around the variable.

2. Another is we can get the output of a module and store it in a variable using `register` keyword, and then we can use that variable later in the playbook. Example of this is below:
```yaml
- name: Confirming application status
  shell: ps aux | grep node
  register: app_status
- debug: msg={{app_status.stdout_lines}}
```

3. We can also use `set_fact` module to set a variable in the playbook, which can be used later in the playbook. Example of this is below:
```yaml
- name: Set a variable
  set_fact:
    app_status: running
```

### Different ways to define variables in Ansible:
1. In the playbook itself using `vars` keyword. Example of this is shown below:
```yaml
- name: deploy nodejs app
  hosts: 143.244.141.229
  vars:
    app_name: nodejs-app
    app_version: 1.0.0
    app_tar_file: "{{ app_name }}-{{ app_version }}.tgz"
    app_dest: /home/anant
  tasks:
    - name: Copy and unpack the nodejs tar file
      unarchive:
        src: /home/anantluthra/ans-projs/nodejs-app/{{ app_tar_file }}
        dest: "{{ app_dest }}"
        remote_src: yes
```
2. In a separate file using `vars_files` keyword. Example of this is shown below:
```yaml
- name: deploy nodejs app
  hosts: 143.244.141.229
  vars_files:
    - vars.yml
  tasks:
    - name: Copy and unpack the nodejs tar file
    .... and so on...
```
Vars file `vars.yml` will have below content:
```yaml
app_name: nodejs-app
app_version: 1.0.0
app_tar_file: "{{ app_name }}-{{ app_version }}.tgz"
app_dest: /home/anant
```

3. In the inventory file using `vars` keyword. Example of this is shown below:
```ini
[webserver]
143.244.141.229
[webserver:vars]
app_name=nodejs-app
```
4. In the command line using `-e` or `--extra-vars` option. Example of this is shown below:
```bash
ansible-playbook playbook.yml -e "app_name=nodejs-app app_version=1.0.0"
```

Note: We should avoid naming our variables with python reserved keywords like `list`, `dict`, `str`, etc, and playbook keywords like `hosts`, `tasks`, `vars`, etc, as it will throw an error.

## Using find module in Ansible
- The `find` module is used where we need to get the file or directory information from the remote server for doing some stuff, like renaming, moving, deleting, etc. It is used to search for files and directories on remote hosts based on various criteria such as name, size, permissions, and more.
- Example of using `find` module is below:
```yaml
- name: Find all .log files in /var/log directory
  find:
    paths: /var/log
    patterns: "*.log"
  register: log_files
- name: Display the found log files
  debug:
    var: log_files.files
```

## Stat module in Ansible
- The `stat` module is used to retrieve information about files and directories on remote hosts. It provides details such as file size, permissions, ownership, and modification time. This module is useful for checking the existence of files or directories and gathering their attributes before performing further actions.
- Example of using `stat` module is below:
```yaml
- name: Check the status of a file
  stat:
    path: /path/to/file
  register: file_stat
- name: Display the file status
  debug:
    var: file_stat.stat
```

## Conditionals in Ansible
- Conditionals in Ansible allow you to control the execution of tasks based on certain conditions. You can use the `when` keyword to specify a condition that must be met for a task to run. This is useful for making your playbooks more dynamic and adaptable to different scenarios.
- Example of using conditionals in Ansible is below:
```yaml
- name: Install nginx only if it is not already installed
  apt:
    name: nginx
    state: present
  when: ansible_facts.packages['nginx'] is not defined
```

## Creating user & group and assigning permissions
- The `user` module is used to create and manage user accounts on remote hosts. You can specify the username, group, home directory, shell, and other attributes. The `group` module is used to create and manage groups.
- Example of creating a user and group and assigning permissions is below:
```yaml
- name: Create a new group
  group:
    name: mygroup
    state: present
- name: Create a new user and assign to the group
  user:
    name: myuser
    group: mygroup
    state: present
    shell: /bin/bash
- name: Set permissions for the user's home directory
  file:
    path: /home/myuser
    owner: myuser
    group: mygroup
    mode: '0755'
```

## Editing files using Ansible

### Using block directive
- The `block` directive in Ansible allows you to group multiple tasks together and apply common attributes, such as error handling or conditional execution, to all tasks within the block. This is useful for organizing your playbooks and managing complex workflows.
- Example of using `block` in Ansible is below:
```yaml
- name: Start nexus play with nexus user
  hosts: webserver
  vars_files:
    - "my-vars.yaml"
  tasks:
    - name: set run_as_user to nexus
      blockinfile:
        path: /opt/nexus/bin/nexus.rc
        block: |
          run_as_user="nexus"
```

### Using lineinfile module
- The `lineinfile` module in Ansible is used to manage lines in text files. It allows you to add, modify, or remove specific lines based on patterns. This is particularly useful for configuration files where you need to ensure certain settings are present or absent.
- Example of using `lineinfile` module is below:
```yaml
  tasks:
    - name: set run_as_user to nexus
      lineinfile:
        path: /opt/nexus/bin/nexus.rc
        line: 'run_as_user="nexus"'
        create: yes
        owner: nexus
        group: nexus
        mode: "0644"
```
- Above example was just creating the file if it doesn't exist, and adding the line to it. We can also use `regexp` parameter to search for a specific line and replace it with the new line. Example of this is below:
```yaml
  tasks:
    - name: set run_as_user to nexus
      lineinfile:
        path: /opt/nexus/bin/nexus.rc
        regexp: '^run_as_user='
        line: 'run_as_user="nexus"'
        create: yes
        owner: nexus
        group: nexus
        mode: "0644"
```

## Using wait_for module
- The `wait_for` module in Ansible is used to pause the execution of a playbook until a certain condition is met. This can be useful for waiting for a service to start, a port to become available, or a file to be created. You can specify the timeout and the condition to wait for.
- Example of using `wait_for` module is below:
```yaml
- name: Wait for Nexus port 8081 to open
  ansible.builtin.wait_for:
    host: 127.0.0.1
    port: 8081
    state: started
    delay: 10
    timeout: 120
```

## Adding a group to a user
- We can use the `user` module to add a user to a group in Ansible. This is useful for managing user permissions and access control on remote hosts. You can specify the username and the group name to which the user should be added.
- But after adding a user to a group, the change will not be reflected in the current session. So we need to reset the connection to reflect the added group. We can use `meta: reset_connection` for this purpose.
- Example of adding a user to a group and resetting the connection is below:
```yaml
- name: add ec2-user to docker group
  hosts: docker_server
  become: yes
  tasks:
    - name: add ec2-user to docker group
      user:
        name: ec2-user
        group: docker
    - name: reset the connection # to reflect the added group
      meta: reset_connection
```

## Using docker module in Ansible
- The `docker_container` module in Ansible is used to manage Docker containers on remote hosts. It allows you to create, start, stop, and remove containers, as well as configure their settings such as environment variables, ports, and volumes. This module is part of the `community.docker` collection.
- Example of using `docker_container` module in Ansible is below:
```yaml
- name: Create a data container
  community.docker.docker_container:
    name: mydata
    image: busybox
    volumes:
      - /data
- name: Start a container with a command
  community.docker.docker_container:
    name: sleepy
    image: ubuntu:14.04
    command: ["sleep", "infinity"]
- name: Add container to networks
  community.docker.docker_container:
    name: sleepy
    networks:
      - name: TestingNet
        ipv4_address: 172.17.0.10
      - name: TestingNet2
        ipv4_address: 172.17.0.11
```

### Using docker compose to deploy a multi-container application
- We can use the `docker_compose` module in Ansible to deploy a multi-container application using a Docker Compose file. This module allows you to manage the lifecycle of your application, including starting, stopping, and removing containers defined in the Compose file. You can specify the path to the Compose file and the desired state of the application.
- Example of using `docker_compose` module in Ansible is below:
```yaml
tasks:
  - name: copy docker compose
    copy:
      src: /path-to-docker-compose.yaml
      dest: /home/ec2-user/docker-compose.yaml

  - name: docker login
    docker_login:
      username: anantluthra
      password: "{{dockerhub_pass}}"

  - name: start container with docker-compose file
    community.docker.docker_compose_v2:
      project_src: /home/ec2-user
      state: present
```

> Important Note: We should always try to make our playbooks more general - so that it can be used for different servers present in different cloud platforms.

## Running ansible playbook through Terraform
- We can run ansible playbook through terraform using `local-exec` provisioner. This is useful when we want to automate the deployment of our application using terraform and ansible together. We can use terraform to create the infrastructure and then use ansible to configure the servers and deploy the application.
- Example of running ansible playbook through terraform is below:
```hcl
resource "null_resource" "ansible_playbook" {
  provisioner "local-exec" {
    command = "ansible-playbook -i inventory playbook.yml"
  }
}
```
- For more detailed info about this proj visit [here](https://github.com/fsiegrist/devops-bootcamp-15-ansible/tree/main/demo-projects/4-ansible-integration-in-terraform#optional-using-the-terraform-null_resource)

## Dynamic Inventory in Ansible
- Dynamic inventory in Ansible allows you to generate the inventory of hosts dynamically, based on external data sources such as cloud providers, databases, or APIs. This is useful when you have a large number of hosts that change frequently, and you want to avoid maintaining a static inventory file. Ansible provides several built-in dynamic inventory scripts for popular cloud providers like AWS, Azure, and GCP.
- Below is an example of using dynamic inventory with AWS EC2 instances: 
`inventory_aws_ec2.yml`
```yaml
---
plugin: aws_ec2
regions:
  - ap-south-1
# filters:
#   tag:Name: dev*
#   instance-state-name: running
keyed_groups:
  - key: tags
    prefix: 'tag'
```
- And this and the hosts file which will be having the ip of static servers - will reside inside the `inventory` directory. And we can mention this in our `ansible.cfg` file as below:
```ini
[defaults]
host_key_checking = False
inventory = ./inventory   # here

enable_plugins = aws_ec2, ini  # we're using aws_ec2 plugin for dynamic inventory.
deprecation_warnings=False

remote_user = ec2-user
private_key_file = ~/.ssh/id_ed25519
```

- We can get the list of all the hosts in our dynamic inventory using the command:
```bash
ansible-inventory -i inventory/inventory_aws_ec2.yml --list
```
or using graph command
```bash
ansible-inventory -i inventory/inventory_aws_ec2.yml --graph
```
We will get output with this graph parameter like this.
```bash
@all:
  |--@tag_Name_dev
  |  |--i-0a1b2c3d4e5f6g7h8
  |  |--i-1a2b3c4d5e6f7g8h9
  |--@tag_Name_prod
  |  |--i-2a3b4c5d6e7f8g9h0
```

And as we've also done grouping of servers in this dynamic inventory we can now mention these groups in our playbook as below:
```yaml
- name: deploy nodejs app
  hosts: tag_Name_dev
  tasks:
    - name: Copy and unpack the nodejs tar file
      unarchive:
        src: /home/anantluthra/ans-projs/nodejs-app/nodejs-app-1.0.0.tgz
        dest: /home/anant
```

## Deploying application into aws eks cluster
- First of all create your eks cluster with nodegroup, and then create a kubeconfig file for your cluster.
Command to get the kubeconfig file for our eks cluster is below:
```bash
aws eks update-kubeconfig --region ap-south-1 --name <cluster-name> --kubeconfig path/to/kubeconfig_<cluster-name>.yaml
```

- And we'll use `kubernetes.core.k8s module` module to deploy our application into the eks cluster. 
- This module have these prerequisites:
  - python >= 3.9
  - kubernetes >= 24.2.0
  - PyYAML >= 3.11
  - jsonpatch

Then we can simply use this module in our playbook to deploy our application into the eks cluster. Example of this is below:
```yaml
---
- name: deploy app in new namespace
  hosts: localhost
  tasks:
    - name: Create a k8s namespace
      kubernetes.core.k8s:
        name: my-app
        api_version: v1
        kind: Namespace
        state: present
        kubeconfig: kubeconfig_my-cluster
    - name: deploy nginx app
      kubernetes.core.k8s:
        src: nginx-config.yaml
        state: present
        kubeconfig: kubeconfig_my-cluster
        namespace: my-app
```
- so above we're creating a new namespace `my-app` in our eks cluster, and then we're deploying our nginx application using the `nginx-config.yaml` file into that namespace.

## Creating dedicated control node for ansible

- We will have a dedicated control node, and a seperate node on which our jenkins server is setup. Then through ansible we'll configure 2 ec2 instance.


### Things to install for setup of control node:
- Install ansible on control node
- Install boto3 and botocore using this command (if you're on a linux machine): This will also install botocore.
```bash
apt install python3-boto3
```
- Then we need aws credentials for our control node because we'll setup dynamic inventory - which in background requires boto3 which uses aws credentials.
  - And for credentials you can simply copy and paste content of `~/.aws/credentials` file from your local machine to the control node. Or you can also create a new user in aws iam and then generate access key and secret key for that user, and then use those credentials on control node.


- Command to convert new open ssh key to classic open ssh format which has `-----BEGIN RSA PRIVATE KEY-----` in the starting.
```bash
ssh-keygen -p -f key.pem -m pem -P "" -N ""
```

- So the logic is simple - if we have a dedicated control node, we'll need to copy the ansible playbooks from jenkins server to control node, and then run the playbooks from control node to configure the ec2 instances. So we'll use `scp` command to copy the playbooks from jenkins server to control node, and then run the playbooks from control node.
- We'll do the following in our jenkins pipeline script to copy the playbooks from jenkins server to control node:
```groovy
sshagent(credentials: ['ansible-server-key'], executable: '') {
  sh "scp -o StrictHostKeyChecking=no ansible/* root@${ANSIBLE_SERVER}:/root"

  withCredentials([sshUserPrivateKey(credentialsId: 'ec2-server-key', keyFileVariable: 'keyfile', usernameVariable: 'user')]){
      sh 'scp $keyfile root@$ANSIBLE_SERVER:/root/key.pem'
  }
}
```
- Above we're using `sshagent` to use the ssh key for ansible server, and then we're using `scp` command to copy the playbooks from jenkins server to control node. And then we're using `withCredentials` to use the ssh key for ec2 server, and then we're using `scp` command to copy the ssh key from jenkins server to control node.
- If we don't mention root@ before the ip of ansible server - jenkins will attach ansible as user.
```groovy
sh "scp -o StrictHostKeyChecking=no ansible/* root@x.x.x.x:/root"
```
- Make sure to save the ssh key in jenkins credentials with the id `ec2-server-key` and `ansible-server-key` and also make sure to save the ansible server ip in jenkins environment variable with the name `ANSIBLE_SERVER`.
- After copying the playbooks to control node, we'll run the playbooks from control node to configure the ec2 instances. Example of running the playbook from control node is below:
```groovy
// We're using a "SSH Agent" and "SSH Pipline Steps" plugins in jenkins to run the playbook on remote server.
def remote = [:]
remote.name = "ansible-server"
remote.host = ANSIBLE_SERVER
remote.allowAnyHosts = true

// Using withCredentials to use the ssh key for ec2 server
withCredentials([sshUserPrivateKey(credentialsId: 'ansible-server-key', keyFileVariable: 'keyfile', usernameVariable: 'user')]){
    remote.user = user
    remote.identityFile = keyfile
    
    // Like this we can execute any script on remote server
    sshScript remote: remote, script: "./pre-req-installs.sh"

    // Running ansible playbook on remote server
    sshCommand remote: remote, command: "ansible-playbook deploy-docker.yaml"
}
```

- We should have single quotes and a variable with only $ infront of it - to avoid jenkisn warning like below.
```
[Pipeline] sh
Warning: A secret was passed to "sh" using Groovy String interpolation, which is insecure.
		 Affected argument(s) used the following variable(s): [keyfile]
		 See https://jenkins.io/redirect/groovy-string-interpolation for details.
+ scp **** root@x.x.x.x:/root/file.pem
[Pipeline] }
```

- To run commands on a remote server using jenkins we use a plugin named 

**It has to be completed**

## Roles
As your Ansible playbooks become larger and the number of playbooks increases, it gets more and more difficult to manage all these files and keep control over all the plays and tasks. This is where Ansible roles come in and help structure the content.

You can group your content in roles to easily reuse and share them with other users and break up large playbooks into smaller manageable files. Roles can contain

- tasks that the role executes
- static files that the role deploys
- (default) variables for the tasks (which you can overwrite)
- custom modules, which are used within this role

Roles are like small applications that are easy to maintain and reuse in your playbooks. They can be developped and tested separately.

A role has a defined directory structure. So it's easy to navigate and maintain the files of a role.
```
# playbooks
site.yaml
webservers.yaml
fooservers.yaml
roles/
  common/
    tasks/     # mandatory (each role must have at least a tasks folder)
    handlers/
    library/
    files/
    templates/
    vars/
    defaults/
    meta/
  webservers/
    tasks/     # mandatory
    meta/
```

Roles feel like functions: you extract common logic into roles and use it in different places with different paramaters. Default variables allow you to parameterize a role without having to define all the variable values as a user. Only if needed, you can overwrite the default values.
```
ansible/
  roles/
    create_user/  # <--
      defaults/
        main.yaml
      tasks/
        main.yaml
    start_containers/  # <--
      defaults/
        main.yaml
      files/
        docker-compose.yaml
      tasks/
        main.yaml
      vars/
        main.yaml
```
```yaml
- name: Create new linux user
  hosts: all
  become: yes
  vars:
    user_groups: adm, docker
  roles:
    create_user  # <--

- name: Start docker container
  hosts: all
  become: yes
  become_user: fesi
  var_files:
    project-vars
  roles:
    start_containers  # <--
```

You can write your own roles or use existing ones from the community. You can find such roles on [Ansible Galaxy](https://galaxy.ansible.com/home) (example: [Jenkins](https://galaxy.ansible.com/lean_delivery/jenkins)) or from public Git repositories like GitHub (example: [MySQL](https://github.com/geerlingguy/ansible-role-mysql)).

See
- [official doc](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html)
- [variable precedence](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html#variable-precedence-where-should-i-put-a-variable)

- **Order in which ansible looks for files referenced in roles**
When a task inside a role references a relative file path (like in `copy`), Ansible searches in a fixed top-to-bottom fallback order and uses the first match it finds:

1. `roles/<role_name>/files/<file>` — The role's own `files/` directory (highest priority).
2. `roles/<role_name>/<file>` — The root of that role's folder.
3. ` <playbook_dir>/files/<file>` — A `files/` folder next to your main playbook.
4. ` <playbook_dir>/<file>` — The directory where your main playbook lives (your project root).