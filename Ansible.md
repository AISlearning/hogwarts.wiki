# Best practices
https://docs.ansible.com/projects/ansible/latest/tips_tricks/ansible_tips_tricks.html

## Project folder structure
<project-name>/
|./group_vars/ # Apply variables to a group

|--./group_vars/vars.yml # define all variables, including any sensitive ones. 

|--./group_vars/vault.yml # encrypt the contents of the vault file with `ansible-vault encrypt vault.yml`

`ansible-vault view vault.yml`
`ansible-vault edit vault.yml`
https://docs.ansible.com/projects/ansible/latest/tips_tricks/ansible_tips_tricks.html#keep-vaulted-variables-safely-visible

|./host_vars/ # Apply variables to a single host

|--./host_vars/vars.yml

More info:
* [Variables](https://docs.ansible.com/projects/ansible/latest/plugins/vars.html)
* [Ansible Vault](https://docs.ansible.com/projects/ansible/latest/vault_guide/vault_encrypting_content.html)

# Playbook
A playbook is a list of dictionaries.
You run it with: `ansible-playbook playbook.yml` and the following command might be useful: `ansible-playbook --help`.
`ansible-doc -l`
```
---
- 
  name: playbook name
  hosts: all
  tasks:
  - name:
    apt: # <-- This are modules
      name: nginx
      state: present
```
## Playbook verification
* `ansible-playbook playbook.yml --check`
previews playbook changes on host target without applying them.
* `ansible-playbook playbook.yml --check --diff`
Provides a before-and-after comparison of playbook changes (because of --check, without applying the changes)
* `ansible-playbook playbook.yml --syntax-check

### Ansible-lint <-- styling, bugs, etc. detection
Adhere to best practices in your code, can be configured according to your environment

## [Loop](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_loops.html#loops)
```
# Loop of array
---
- 
  name: Install Softwares
  hosts: all
  vars:
    packages:
      - nginx
      - mysql
      - apache
     
  tasks:
  - name:
    apt: 
      name: "{{ item }}"
      state: present
    loop: "{{ packages }}"

# Loop of dictionary
---
- 
  name: Install Softwares
  hosts: all
  vars:
    packages:
      - name: nginx
      - name: mysql
      - name: apache
     
  tasks:
  - name:
    apt: 
      name: "{{ item.name }}"
      state: present
    loop: "{{ packages }}"
```
Loops can also be created with with_*. This signifies a [lookup_plugin](https://docs.ansible.com/projects/ansible/latest/plugins/lookup.html#lookup-plugins) 
```
# Loop of array
---
- 
  name: Install Softwares
  hosts: all     
  tasks:
  - name:
    apt: 
      name: "{{ item }}"
      state: present
    with_items:
      - nginx
      - apache
      - mysql
```
## [Conditionals](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_conditionals.html)
### when
Only run the task if condition is true
```
---
- 
  name: Install Softwares
  hosts: all
  vars:
    packages:
      - name: nginx
        required: True
      - name: mysql
        required: True
      - name: apache
        required: False
     
  tasks:
  - name:
    apt: 
      name: "{{ item.name }}"
      state: present
    when: item.required == True
    loop: "{{ packages }}"
```
As a result only nginx and mysql will be installed, since apache is set to required false.
### Handlers aka notify
Handlers get triggered by tasks in the playbook, only if there are system state or configuration changes associated to that task. This is done with notify
```
---
-
  name: Deploy application
  hosts: application_servers
  tasks:
    - name: Copy application code
      copy:
        src: app_code/
        dest: /opt/application/
      notify: Restart Application Service # This notifies/ calls upon the handler if it has succesfully completed this task
  handlers:
    - name: Restart Application Service
      service:
        name: application_service
        state: restarted
```

## Register
Take the output of a previous task to the next task
```
---
- 
  name: Check the status and email if its down
  hosts: localhost   
  tasks:
  - name: Check service status
    command: service httpd status
    register: command_output # With register you create the command_output variable and write the output of the task to this variable

  - mail:
    to: admin@company.com
    subject: Service Alert
    body: Httpd Service is down
    when: command_output.stdout.find('down') != -1
```

# Variables
Variables can be defined in:
* inventory file
* playbooks
* variable file (default: group_vars/vars.yml host_vars/vars.yml)

For vars to be called upon from a file, you need to enable the vars plugin in the config file:
```
[defaults]

vars_plugins_enabled = host_group_vars
```
https://docs.ansible.com/projects/ansible/latest/plugins/vars.html

Variables can be called upon by placing it between double brackets '{{}}' and quotes (Jinja2 Templating). 
Quotes are exempted in sentences, because the sentence is already between quotes.

## Precedence (where is the variable defined)
* Extra vars (commandline) --> `ansible-playbook playbook.yml --estra-vars "dns-server=10.5.5.6"`
* Playbook Variables
* Host Variables
* Group Variables
https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_variables.html#variable-precedence-where-should-i-put-a-variable

## [Magic variables](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_vars_facts.html#information-about-ansible-magic-variables)
{{ host_vars['web2'].dns_server }}

You use magic variables (hostvars, groups, group_names, inventory_hostname) to access variable values set for ansible. You van use hostvars for example to retrieve a value by a device that originally would be out of its scope. Or use group to retrieve all devices in a group, etc.

This is set by you or as configuration, so gathering facts is not required for this!!

## Ansible facts
{{ ansible_facts['devices']['xvda']['model'] }}
{{ ansible_facts['os_family'] }} aka ansible_os_family

Before running any task in a playbook Ansible runs a task called Gathering Facts. This retrieves all info from a device and is run by the Setup plugin. Gathering Facts is only run on the devices that you're targeting in the playbook.

```
---
- name: Playbook
  hosts: all
  gather_facts: false
  tasks:
  - debug:
```
By default gathering_facts is implicit, so always, unless you do gather_facts: false in the playbook. if you want to make it explicit you change it in the config file:
```
[defaults]

gathering = explicit
```
https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_vars_facts.html#ansible-facts

## Secrets

# Templates/ Jinja2
add .j2 as an extension, so if you template index.html the jinja template will be index.html.j2
```
# playbook.yml
-
  hosts: web_servers
  tasks:
    - name: copy indez.yhml to remote server
      tempalte:
        src: index.html.j2
        dest: /var/www/nginx-default/index.html


# index.html.j2
<!DOCTYPE html>
<html>
<body>
This is {{ inventory_name }} Server
</body>
</html>
```


```
# Filters: String manipulation
The name is {{ my_name }} => The name is Bond
The name is {{ my_name | upper }} => The name is BOND
The name is {{ my_name | lower }} => The name is bond
The name is {{ my_name | title }} => The name is Bond
The name is {{ my_name | replace("Bond", Bourne") }} => The name is BOND
The name is {{ first_name | default("James") }} {{ my_name }} => The name is James Bond

# Filters: Lists and Sets
{{ [1, 2, 3] | min }} =>1
{{ [1, 2, 3] | max }} =>3
{{ [1, 2, 3] | unique }} =>1,2,3
{{ [1, 2, 3] | union([4,5]) }} =>1,2,3,4,5
{{ 100 | random }} =>random number within 0-100
{{ ["The", "name", "is", "Bond"] | join(" ") }} => The name is Bond

# For loops
{% for number in [0,1,2,3,4] %}
{{ number }}
{% endfor %}

0
1
2
3
4

# Conditionals (If-else)
{% for number in [0,1,2,3,4] %}
{% if number == 2%}
{{ number }}
{% endif %}
{% enfor %}

2
```
https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_templating.html
https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_filters.html
https://jinja.palletsprojects.com/en/stable/

# Plugins | [Index of modules and plugins](https://docs.ansible.com/projects/ansible/latest/collections/all_plugins.html#all-modules-and-plugins)
Plugins allow you to communicate with third-parties, etc. and do more than ansible.builtin module (core functionality)
* Dynamic Inventory plugin
* Module Plugin
* Action Plugins
* Lookup Plugin
* Filter Plugin
* Connection Plugin
* Callback Plugins

# config file -- ansible.cfg
`ansible-config dump` # Show the current used config settings

Precedence order of the config file:
1. ANSIBLE_CONFIG (environment variable if set)

One-time use only 
`$ANSIBLE_CONFIG=/... ansible-playbook playbook.yml`

Persistent for entire shell session
`export ANSIBLE_CONFIG="/...."` with
`$ANSIBLE_CONFIG ansible-playbook playbook.yml`

2. ansible.cfg (in the current directory)
3. ~/.ansible.cfg (in the home directory)
4. /etc/ansible/ansible.cfg

You can also put individual key values as environment variable and give it when running a playbook. Check the documentation for the environment value naming: `$ANSIBLE_HOME=ansible.cfg ansible-playbook playbook.yml`
<img width="351" height="43" alt="image" src="https://github.com/user-attachments/assets/3b51e1ff-0778-4674-8a68-973bfa9bd128" />
https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html

These are a few sections in the config file. Defaults is the most used section, there are many more:
```
[defaults]
home = ~/.ansible # default root path for ansible config files on the controller
inventory=/etc/ansible/hosts
log_path = /var/log/ansible.log
library = /usr/share/my_modules
roles_path=/home/student/.ansible/roles:/usr/share/ansible/roles:/etc/ansible/roles
action_plugins = /usr/share/ansible/plugins/action

gathering = implicit

# SSH timeout
timeout = 10
forks = 5 # How many hosts should ansible target per time

host_key_checking=False
[inventory]
enable_plugins = host_list, virtualbox, yaml, constructed

[privilege_escalation]
[paramiko_connection]
[ssh_connection]
[persistent_connection]
[colors]
```

# Inventory file
* Default location for this file is /etc/ansible/hosts
* `ansible-playbook playbook.yml -y inventory.yml` or `ansible-playbook playbook.yml -i inventory.ini`
* use the inventory key in the [defaults] section of ansible.cfg -- see previous section: ansible.cfg
## Inventory parameters
```
ansible_connection=ssh/winrm/localhost
ansible_port=22/<whatever you choose>
ansible_user=root/administrator
ansible_ssh_pass=<clear-text password> # use Ansible vault to encrypt the password and make it more safe
```
For Windows its `ansible_pass=` instead of `ansible_ssh_pass=`

# Installation
`sudo apt update`

`sudo apt upgrade`

`sudo apt install python3`

`sudo apt install ansible`

#ansible from the default apt repository is out of date, same for debian. So below 2 commands are debian and ubuntu only.
```
sudo apt install software-properties-common # Installed by default
sudo add-apt-repository --yes --update ppa:ansible/ansible 
```

## User-only install
`python3 -m pip install --user ansible`
--user installs are self-contained in ~/.local

To not build upon the system-wide python install, you use virtual environments.
https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/

## Check
`py --version`

`ansible --version`

# Ansible Roles
* Makse your code sharable/ reusable for others
* Default location for your roles are in the current directory under the folder roles, and otherwise /etc/ansible/roles.
* use the roles_path key in the [defaults] section of ansible.cfg -- see previous section: ansible.cfg, `roles_path = /etc/ansible/roles`
* Check whcich roles you're using: `ansible-galaxy list`
* Use a role: `ansible-galaxy install AISlearning.mysql`, and after you can define it in your playbook

Run the following command to get the folder hierarchy/setup of a role, according to best practices: `ansible-galaxy init ${role-name}`. Below this setup is layed out. 

|-- mysql
|-- ./mysql/README.md
|-- ./mysql/templates
|-- ./mysql/tasks
|-- ./mysql/handlers
|-- ./mysql/vars # your variables
|-- ./mysql/defaults # default variables
|-- ./mysql/meta

The playbook will look like this:
```
---
  - 
    name: Install and configure SQL servers
    hosts: sql_servers
    roles: # Or define it as an array instead of a dictionary
      - role: mysql
        become: yes
        vars: mysql_user_name: db_user
```

# Ansible Collections
* Package modules, roles, plugins, etc.
* Used by vendors, third-party to distribute
`ansible-galaxy collection install network.cisco`
https://docs.ansible.com/projects/ansible/latest/collections/index.html
