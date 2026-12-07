## shell disadvantages
  1. **No idempotency**
  2. **No error handling**
  3. **Shell is imperative, commands should be in order**
  4. **can't handle at a scale**
  5. **Homogenous -> works only for specific distro**
  6. **can't store secrets securely**

  ## Configuration
 - **Plain server -> ready to host application**
     - **Installing programming language**
     - **Creating system user**
     - **Creating app directory**
     - **Downloading code**
     - **Unzipping code**
     - **Installing dependencies**
     - **Creating systemctl service files**
     - **Loading data if necessary**
     - **Starting the server**

**CRUD**
- **Reading the configuration -> what is there inside server**
- **updating the configuration -> update the script and run it**
- **Delete the configuration -> write the script and run it**
 
 ![Ansible Logo](./ansible.svg)
 

## Inventory 
- **inventory means list of items in ansible**
- **in Linux--> we call commands**
- **in Ansible --> we call  module/Collection**
- **ansible adhoc command -> we use in emergency purpose targeting one time simple task**
    - **ansible all -i 172.31.33.29, -e ansible_user=ec2-user -e ansible_password=DevOps321 -m ping**
    - **ansible all -i 172.31.33.29, -e ansible_user=ec2-user -e ansible_password=DevOps321 -b -m dnf -a "name=nginx state=installed"**
    - **Repetitive -> we will keep all the modules in a file called playbook. It is YAML based**

# DTO --> Data Tranfor Objects
  - **YAML  :-> Yet another markup language**
  - **HTML  :-> Hyper text markup language**
  - **XML   :-> Extensive markup language**
  - **JSON  :-> Java Script object notation**

- **[]** --it indicates in ansible **List**
- **{}** --it indicates **map/objects**

- **ansible everything is module or collection**
- **Inventory** --> machines ansible is tracking

- **ansible-inventory -i inventory.ini --graph**
- **ansible-inventory -i inventory.ini --graph databas**
- **ansible-inventory -i inventory.ini --graph backed-server**
- **ansible-inventory -i inventory.ini --graph frontend-server**
- **ansible-inventory -i inventory.ini --graph ungrouped**

![Ansible Logo](./inventrory-graph.JPG)
    
- When your inventory is configured correctly, you will see a clean tree structure like this:

# How to run ansible playbook
 - **Methede 1**
    - ansible-playbook -i inventory.ini -e ansible_user=ec2-user ansible_password=DevOps321 playbook name
    
    **Example** 
    - **ansible-playbook -i inventory.ini -e ansible_user=ec2-user -e ansible_password=DevOps321 04-nginx.yaml**
## How to run play book in local host
 - **ansible-playbook -i inventory.ini 07-task-level-var.yaml**

## How to execute paly book without menction varaiable in the file
- **ansible-playbook -i inventory.ini 11-cmd-line-var.yaml -e "person=chandu"**

## Variable Prefarences
 - 1st prefarence cmd
 - 2nd preference task level
 - 3rd prefarences File
 - 4th prefarence prompt
 - 5th play-book-level
 - 6th from inventory

## Data Types
 - **Variables**
 - **Dta Types**
 - **Conditions**
 - **Functions**
 - **Loops**
 - **Error Handling**

 ## Variables=facts
 - we can call facts in ansible 
 - gather facts -> gather target machine  facts/variables
 - special variable in **asible_facts**
## Data types
## ansible configuration
- default /etc/ansible/ansible.cfg  
## set environmenr variable
- **export ANSIBLE_CONFIG=/home/ec2-user/ansible-test/ansible.cfg**
## unset environment variable
- **unset ANSIBLE_CONFIG**

- 1. ANSIBLE_CONFIG: **An environment variable pointing directly to a specific file.**
- 2. ansible.cfg: **Located in your current working directory (best practice for project-specific settings).**
- 3. ~/.ansible.cfg: **Located in the user's home directory**
- 4. /etc/ansible/ansible.cfg: **The global, system-wide default file**

