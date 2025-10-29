# Deploy Task Manager GraphQL API using Ansible (Local WSL Deployment)

Deploying the Task Manager GraphQL API locally in a WSL (Windows Subsystem for Linux) environment using Ansible.

## Folder Structure
```text
GraphQL_Task_Manager_API/
├─ graphql/
│ └─ schema.js
├─ models/
│ └─ Task.js
├─ index.js
├── deploy.yml         
├── inventory.ini 
├─ package.json
└─ .env
```

## Installation
### 1. Check WSL installation
wsl --list --verbose
### Check WSL version
wsl --version
### Install WSL if not
wsl --install
### Launch WSL
wsl
### Update package lists
sudo apt update
sudo apt upgrade -y
### Add the Ansible PPA
sudo apt install software-properties-common -y
sudo add-apt-repository --yes --update ppa:ansible/ansible
### Install Ansible
sudo apt update
sudo apt install ansible -y
### Verify installation
ansible --version
### deploy
ansible-playbook deploy.yml

## Example Operations
### Create Task
```text
mutation {
  createTask(input: {title: "Finish GraphQL API", description: "Write server, schema and resolvers", status: "IN_PROGRESS", dueDate: "2025-09-30T00:00:00.000Z"}) {
    id
    title
    status
    dueDate
    createdAt
  }
}
```
### List Tasks
```text
query {
  tasks {
    id
    title
    status
    description
    dueDate
    createdAt
  }
}
```
### Get single task:
```text
query {
  task(id: "PUT_TASK_ID_HERE") {
    id
    title
    status
  }
}
```
### Patch status (quick status update):
```text
mutation {
  patchTaskStatus(id:"PUT_ID", status:"DONE") {
    id
    title
    status
  }
}
```
### Update Task
```text
mutation {
  updateTask(id: "PUT_ID", input:{title:"Updated title", description:"Updated desc", status:"DONE", dueDate:"2025-10-01T00:00:00.000Z"}) {
    id
    title
    status
    updatedAt
  }
}
```
### Delete Task
```text
mutation {
  deleteTask(id: "PUT_ID")
}
```
