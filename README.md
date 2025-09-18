# oddball-code-challenge-repo-1758233770651-bergman-engineer

# Coding Challenge

## Problem Description
Hello, Josh! As a DevOps Engineer focused on federal programs, your task is to create a CI/CD pipeline that automates the deployment of a simple web application to an AWS ECS environment. This challenge will test your skills in scripting, containerization, and automation. You'll be working with Github Actions, Docker, and Terraform to accomplish this. 

The goal is to create a complete CI/CD process that builds your application, runs tests, and deploys it to AWS ECS. You will also be required to write Ansible playbooks to handle the configuration of the application.

## Requirements
1. **Build and Deploy**: Create a Docker container for a simple Node.js application.
2. **CI/CD Pipeline**: Use Github Actions to automate the build and deployment process.
3. **Infrastructure as Code**: Write a Terraform configuration to set up the necessary AWS services (ECS, RDS, etc.).
4. **Configuration Management**: Write an Ansible playbook to configure your application once it's deployed.
5. **Documentation**: Document your setup process and provide instructions on how to run your CI/CD pipeline.

## Technical Specifications
- **Application**: Use a simple Node.js application which can be found in the provided starter code.
- **Containerization**: Create a Dockerfile that can build your application into a container.
- **AWS Services**: Use AWS ECS for container orchestration and RDS for any database requirements.
- **Github Actions**: Create a `.github/workflows/main.yml` file to define your CI/CD pipeline.
- **Terraform**: Create a `main.tf` file that sets up the required AWS infrastructure.
- **Ansible**: Write a playbook `setup.yml` to configure your application after deployment.

### Starter Code
Below are the starter files with intentional bugs for you to identify and fix:

**1. `Dockerfile`**
```dockerfile
# Dockerfile for Node.js application
FROM node:14

# Set the working directory
WORKDIR /usr/src/app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the application files
COPY . .

# Expose the port the app runs on
EXPOSE 3000

# Start the application
CMD ["node", "app.js"]
```

**2. `app.js`**
```javascript
const express = require('express');
const app = express();
const port = 3000;

app.get('/', (req, res) => {
    res.send('Hello World!');
});

app.listen(port, () => {
    console.log(`App running on http://localhost:${port}`);
});
```

**3. `main.tf`**
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_ecs_cluster" "my_cluster" {
  name = "my-cluster"
}

resource "aws_ecs_task_definition" "my_task" {
  family                   = "my-task"
  network_mode            = "bridge"
  
  container_definitions = jsonencode([{
    name      = "my-app"
    image     = "my-app-image"
    memory    = 512
    cpu       = 256
    essential = true
    portMappings = [{
      containerPort = 3000
      hostPort      = 3000
      protocol      = "tcp"
    }]
  }])
}

resource "aws_ecs_service" "my_service" {
  name            = "my-service"
  cluster         = aws_ecs_cluster.my_cluster.id
  task_definition = aws_ecs_task_definition.my_task.id
  desired_count   = 1

  launch_type = "EC2"
}
```

**4. `setup.yml`**
```yaml
---
- name: Setup application
  hosts: all
  tasks:
    - name: Ensure Node.js is installed
      apt:
        name: nodejs
        state: present

    - name: Ensure npm is installed
      apt:
        name: npm
        state: present

    - name: Start the application
      command: node /usr/src/app/app.js
```

## Evaluation Criteria
Your submission will be evaluated based on the following criteria:
- **Functionality**: Does the CI/CD pipeline successfully build, test, and deploy the application?
- **Code Quality**: Is the code well-organized and follows best practices?
- **Documentation**: Is there clear documentation on how to set up and run the project?
- **Bug Identification**: Were you able to identify and fix the bugs in the starter code?
- **Use of Tools**: Proper usage of Docker, Github Actions, Terraform, and Ansible.

## Submission Instructions
1. Fork the provided repository to your own GitHub account.
2. Complete the coding challenge by implementing the above requirements.
3. Push your changes to your forked repository.
4. Submit a link to your repository along with a brief description of your setup process and any challenges you faced.

Good luck, Josh! We look forward to seeing your DevOps skills in action!