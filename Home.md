# Description
What is this application? What does it do? 

What subsections do we need here?

Type: Web application

Link: https://vrjd5z6e2e.execute-api.us-east-1.amazonaws.com/dev

Stack: Python/Flask, MongoDB, AWS Serverless (Lambda and API Gateway)

# Repository
https://github.com/dag-hammarskjold-library/itp-process

# Users and Stakeholders
Producers of the ITPP; Consumers of the ITPP

Also who requests changes, who implements changes, who deploys updates, etc.?


# Deployment and Infrastructure
Zappa -> Lambda & API Gateway

Details: CI/CD (where to look), how to trigger a deployment, etc.

Parameters in use (Parameter Store)

# Monitoring
Cloudwatch (itp-process log group)

How to determine if the app is running.

NB: Exclude this section for applications that aren't in continual operation (i.e., standalone scripts)

# Administration
What are the regular and ad-hoc tasks that administrators need to perform?
