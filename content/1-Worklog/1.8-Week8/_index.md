---
title: "Week 8 Worklog"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Learn how to manage servers and perform administrative tasks using AWS Systems Manager.
* Learn how to securely connect to EC2 instances through Session Manager.
* Become familiar with AWS CloudFormation and the Infrastructure as Code (IaC) approach.
* Learn how to combine AWS Lambda, Amazon S3, and Amazon DynamoDB in a serverless architecture.
* Attend the Meetup to gain additional knowledge about AI Agents and learn from practical deployment experiences.

### Tasks Completed in Week 8:

| Day | Tasks | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Monday | - Created a VPC and Windows EC2 instances, and configured an IAM Role for EC2 to use AWS Systems Manager. <br> - Learned about and practiced using Patch Manager to automate security and operating system patching. <br> - Used Run Command to execute commands remotely on EC2 instances. | 09/11/2026 | 09/11/2026 | [AWS Systems Manager](https://000031.awsfcaj.com/) |
| Tuesday | - Learned how to use Session Manager to connect to and manage servers remotely. <br> - Practiced connecting to EC2 instances in Public Subnets and Private Subnets through Session Manager. <br> - Learned how to configure IAM Roles and VPC Endpoints, store session logs in Amazon S3, and use Port Forwarding to establish RDP connections to Windows EC2 instances. | 10/11/2026 | 10/11/2026 | [Systems Manager Session Manager](https://000058.awsfcaj.com/) |
| Wednesday | - Visited the office for internship activities. <br> - Learned about the Infrastructure as Code (IaC) approach. <br> - Practiced writing CloudFormation templates and deploying and managing stacks using AWS CloudShell and AWS CLI. <br> - Explored advanced AWS CloudFormation features, including: <br> + Custom Resources. <br> + Mappings. <br> + StackSets. <br> + Drift Detection. | 11/11/2026 | 11/11/2026 | [AWS CloudFormation](https://000037.awsfcaj.com/) |
| Thursday | - Learned about serverless backend architecture using AWS Lambda, Amazon S3, and Amazon DynamoDB. <br> - Practiced writing Lambda functions in Node.js to automatically resize and optimize images stored in Amazon S3. <br> - Used Python to write data to Amazon DynamoDB. <br> - Learned how to configure IAM Roles and IAM Policies to grant permissions between services and test system functionality. | 12/11/2026 | 12/11/2026 | [Lambda, S3, and DynamoDB](https://000078.awsfcaj.com/) |
| Friday | - Reviewed the knowledge and practical activities completed during Week 8, including: <br> + AWS Systems Manager. <br> + Systems Manager Session Manager. <br> + AWS CloudFormation. <br> + Serverless Backend with Lambda, S3, DynamoDB. <br> - Updated the internship worklog on the website. | 13/11/2026 | 13/11/2026 | [GitHub](https://github.com/QuangVy999/aws-quangvy-template) |
| Saturday | - Attended a Meetup focused on AI Agents. <br> - Listened to speakers share their experiences in developing AI Agents from prototype to production, the risks associated with AI adoption, and the features of Amazon Bedrock AgentCore. <br> - Watched a live demonstration of an AI Agent. | 14/11/2026 | 14/11/2026 | [Event](https://aws-quangvy-template.vercel.app/vi/4-eventparticipated/4.2-event2/) |

### Results Achieved in Week 8:

* Created a VPC and Windows EC2 instances, and configured an IAM Role to use AWS Systems Manager. Through hands-on practice, I learned how to automate security and operating system patching using Patch Manager and execute commands remotely using Run Command.
* Connected to EC2 instances in Public Subnets and Private Subnets through Session Manager without opening inbound SSH ports for direct connections.
* Gained a better understanding of how to configure IAM Roles and VPC Endpoints, store session logs in Amazon S3, and use Port Forwarding to establish RDP connections to Windows EC2 instances.
* Wrote CloudFormation templates and deployed and managed stacks using AWS CloudShell and AWS CLI. Through this practice, I gained a better understanding of how to manage and deploy infrastructure using the Infrastructure as Code (IaC) approach.
* Became familiar with advanced AWS CloudFormation features such as Custom Resources, Mappings, StackSets, and Drift Detection.
* Practiced writing Lambda functions in Node.js to automatically resize and optimize images stored in Amazon S3, and used Python to write data to Amazon DynamoDB.
* Gained a better understanding of how AWS Lambda, Amazon S3, and Amazon DynamoDB work together in a serverless architecture. Through hands-on practice, I also gained a better understanding of the roles of IAM Roles and IAM Policies in granting permissions between services and how to test system functionality.
* Reviewed the knowledge gained and updated the internship worklog for Week 8 on the website.
* Through the Meetup, I gained additional knowledge about building and deploying AI Agents, the risks to consider when adopting AI, and the features of Amazon Bedrock AgentCore. The live demonstration also helped me better understand how AI Agents are applied in real-world scenarios.