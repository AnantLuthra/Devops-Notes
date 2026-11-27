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

