# Setup GitLab via Docker and Ansible

## Goal

Set up `GitLab` via `Ansible` and `Docker` to use it in a non-production environment.

Note: `Ansible` needs SSH access to the target machine. You can find out how to configure SSH access in the docker container at [https://github.com/Frunza/configure-docker-container-with-ssh-access](https://github.com/Frunza/configure-docker-container-with-ssh-access)

## Prerequisites

A Linux or MacOS machine for local development. If you are running Windows, you first need to set up the *Windows Subsystem for Linux (WSL)* environment.

You need `docker cli` on your machine for testing purposes, and/or on the machines that run your pipeline.
You can check this by running the following command:
```sh
docker --version
```

A virtual machine that you can use to set up `GitLab`. I am using an `Ubuntu` virtual machine in this tutorial.

## Containerization preparation

Let's prepare the setup to run everything in containers. First, let's create a `Dockerfile` where we set up `Ansible`:
```sh
FROM alpine:3.18.0

# Define the environment variable
ARG SSH_PRIVATE_KEY
# Create the .ssh directory if it doesn't exist
RUN mkdir -p /root/.ssh
# Write the private key content to id_rsa file
RUN echo "$SSH_PRIVATE_KEY" | tr -d '\r' > /root/.ssh/id_rsa && chmod 600 /root/.ssh/id_rsa

# Install ansible
RUN apk --no-cache add ansible=7.5.0-r0

# Install the community.docker collection
RUN ansible-galaxy collection install community.docker

# Copy scripts to the expected location
COPY ./scripts /app
# Copy ansible to the expected location
COPY ./ansible /app/ansible
```
Here we first add an SSH key via a build argument, which we provide as an environment variable. We then create the directory and copy the content of the argument into a file at the correct location. The next step is to install `Ansible`, which we do by using a fixed version. Now we can install the *community.docker* collection, which will be needed later. At the end we copy our own stuff.

Now we can create a `Docker` compose file with a service that runs `Ansible`:
```yaml
services:
  main:
    image: ansiblegitlab
    network_mode: host
    working_dir: /app
    environment:
      # location of ansible config: https://docs.ansible.com/ansible/latest/reference_appendices/config.html#ansible-configuration-settings-locations
      - ANSIBLE_CONFIG=/app/ansible/ansible.cfg
    entrypoint: ["sh", "-c"]
    command: ["sh runAnsible.sh"]
```
The service is called *main*, and it runs a script for `Ansible`. We also have an environment variables with the SSH key needed to connect to the virtual machines, used by `Ansible`.

The *runAnsible.sh* script just runs our `Ansible` playbooks:
```sh
#!/bin/sh

# Exit immediately if a simple command exits with a nonzero exit value
set -e

echo "Running Ansible playbooks..."
ansible-playbook -i ansible/inventory.ini ansible/preflight.yml
ansible-playbook -i ansible/inventory.ini ansible/docker.yml
ansible-playbook -i ansible/inventory.ini ansible/gitlab.yml
```

First of all, let's go over the validation playbook:
```yaml
# ansible/preflight.yml
- name: Validate inventory
  hosts: localhost
  gather_facts: false

  tasks:
    - name: Ensure exactly one server exists
      ansible.builtin.assert:
        that:
          - groups['server'] is defined
          - groups['server'] | length == 1
        fail_msg: "Inventory must define exactly one host in [server]"
```
Here we only check that we have exactly one server.

The second playbook sets up `Docker`:
```yaml
# ansible/docker.yml
- name: Setup Docker
  hosts:
    - server
  gather_facts: true
  become: true
  vars:
    dockerVersion: "5:29.4.0-1~ubuntu.22.04~jammy"

  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Install required packages
      apt:
        name:
          - ca-certificates
          - curl
          - gnupg
        state: present

    - name: Create keyrings directory
      file:
        path: /etc/apt/keyrings
        state: directory
        mode: '0755'

    - name: Add Docker GPG key
      get_url:
        url: https://download.docker.com/linux/ubuntu/gpg
        dest: /etc/apt/keyrings/docker.asc
        mode: '0644'

    - name: Add Docker repository
      apt_repository:
        repo: "deb [signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu {{ ansible_distribution_release }} stable"
        state: present
      register: dockerRepo

    - name: Update apt cache after adding Docker repo
      apt:
        update_cache: yes
      when: dockerRepo.changed

    - name: Remove hold from Docker packages
      dpkg_selections:
        name: "{{ item }}"
        selection: install
      loop:
        - docker-ce
        - docker-ce-cli
        - containerd.io
        - docker-compose-plugin

    - name: Install specific Docker version
      apt:
        name:
          - "docker-ce={{ dockerVersion }}"
          - "docker-ce-cli={{ dockerVersion }}"
          - containerd.io
          - docker-compose-plugin
        state: present
        allow_downgrade: yes

    - name: Hold Docker packages
      dpkg_selections:
        name: "{{ item }}"
        selection: hold
      loop:
        - docker-ce
        - docker-ce-cli
        - containerd.io
        - docker-compose-plugin

    - name: Ensure Docker service is enabled and running
      systemd:
        name: docker
        enabled: yes
        state: started
```
You can find a tutorial about how to properly set up `Docker` in a virtual machine at [https://github.com/Frunza/setup-docker-via-ansible](https://github.com/Frunza/setup-docker-via-ansible), so I am not going to go into details here.

Let's create some basic `Ansible` configuration:
```sh
# ansible/ansible.cfg
[defaults]
host_key_checking = False
remote_user = ubuntu
interpreter_python = auto_silent

[privilege_escalation]
become = True
become_method = sudo
become_user = root
```
Depending on your virtual machines, you might want to set the *remote_user* to root also, if you so desire.
The inventory file can look like:
```sh
# ansible/inventory.ini
[server]
192.168.2.1
```
Don't forget to update the host with your target virtual machine.

## Implementation

Now we can go through the playbook that sets up `GitLab`:
```yaml
# ansible/gitlab.yml
- name: Setup GitLab with Docker Compose
  hosts:
    - server
  gather_facts: true
  become: true
  vars:
    gitlabVersion: "17.9.2-ce.0"
    gitlabHome: "/srv/gitlab"
    gitlabHostname: "gitlab.example.com"
    gitlabSshPort: 2222

  tasks:
    - name: Create GitLab directories
      file:
        path: "{{ gitlabHome }}/{{ item }}"
        state: directory
        mode: "0755"
      loop:
        - config
        - logs
        - data

    - name: Create docker-compose.yml
      copy:
        dest: "{{ gitlabHome }}/docker-compose.yml"
        mode: "0644"
        content: |
          services:
            gitlab:
              image: gitlab/gitlab-ce:{{ gitlabVersion }}
              container_name: gitlab
              hostname: {{ gitlabHostname }}
              restart: always

              shm_size: "256m"

              ports:
                - "80:80"
                - "443:443"
                - "{{ gitlabSshPort }}:22"

              environment:
                GITLAB_OMNIBUS_CONFIG: |
                  external_url 'http://{{ gitlabHostname }}'
                  gitlab_rails['gitlab_shell_ssh_port'] = {{ gitlabSshPort }}

              volumes:
                - {{ gitlabHome }}/config:/etc/gitlab
                - {{ gitlabHome }}/logs:/var/log/gitlab
                - {{ gitlabHome }}/data:/var/opt/gitlab

    - name: Start GitLab
      community.docker.docker_compose_v2:
        project_src: "{{ gitlabHome }}"
        state: present
        pull: always
        recreate: auto

    - name: Wait for GitLab login page
      uri:
        url: "http://{{ inventory_hostname }}/users/sign_in"
        method: GET
        return_content: false
        status_code: [200, 302]
      register: result
      retries: 60
      delay: 10
      until: result.status in [200, 302]
```
The `GitLab` setup takes place via `Docker`.
The first task creates common `GitLab` directories. More about this and setting up `GitLab` via `Docker` can be found at *https://docs.gitlab.com/install/docker/installation/*.
The second task creates the *docker-compose.yml* files, which contains your `GitLab` configuration. You will probably have to change the hostname, which is used as a variable. You should also change the `GitLab` version. If you are following this at home and you use MacOS, you must add *platform: linux/amd64* to the configuration, so you can put it below *container_name: gitlab*, for example.
The third task starts `GitLab`, and the last one waits for it to start. Note that here we test against the IP of the virtual machine, in case the hostmane is not set up via a read DNS. Depending on your environment this might take longer, even around 10 minutes.

## Trying things out

Now you can access `GitLab` in your browser at *http://gitlab.example.com*. This will open the login page. To find out the password of the *root* user you can go inside the virtual machine where `GitLab` is running and call:
```sh
sudo docker exec -it gitlab cat /etc/gitlab/initial_root_password
```

## Considerations

If you are just testing this, and there is no real domain as declared in the `GitLab` hostname, you can add a host locally and point it to the IP of the virtual machine:
```sh
sudo nano /etc/hosts
```
, and add something like:
```sh
192.168.2.1 gitlab.example.com
```
Do not forget to use the IP of your virtual machine.
You can test this by calling:
```sh
ping gitlab.example.com
```

If you use MacOS to create your virtual machine, you need to do some extra configuration on it:
```sh
sudo apt install -y qemu-user-static binfmt-support
sudo docker run --rm --privileged tonistiigi/binfmt --install amd64
```
Make sure you already have `Docker` set up first. To verify if this worked you can call:
```sh
ls /proc/sys/fs/binfmt_misc/
```
, where you are looking for something like
```sh
qemu-aarch64
qemu-x86_64
```
