---
title: "Week 6 Worklog"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Learn about advanced Amazon CloudFront features and how to use Lambda@Edge.
* Become familiar with AWS Managed Microsoft AD and how to configure EC2 instances to join a domain.
* Learn about the virtual machine migration process using AWS VM Import/Export.
* Learn how to use AWS Lambda to automate the starting and stopping of EC2 instances to optimize operational costs.

### Tasks Completed in Week 6:

| Day | Tasks | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Monday | - Learned about advanced Amazon CloudFront features combined with Lambda@Edge. <br> - Practiced deploying and configuring the following components: <br> + Creating a VPC, an EC2 instance, and an S3 bucket. <br> + Creating a CloudFront Distribution. <br> + Configuring custom error pages. <br> + Creating an Origin Group. <br> + Configuring Response Headers. <br> + Creating a Cache Behavior. <br> + Creating a Lambda@Edge function and associating it with CloudFront. <br> - Learned how a CDN works, how content is cached at edge locations, and the role of Lambda@Edge. | 26/10/2026 | 26/10/2026 | [CloudFront and <br> Lambda@Edge](https://000130.awsfcaj.com/) |
| Tuesday | - Learned about the shared responsibility model and administrative permission groups in AWS Managed Microsoft AD. <br> - Learned how to deploy AWS Managed Microsoft AD. <br> - Practiced configuring EC2 instances to automatically join an AWS Managed Microsoft AD domain and checking connectivity between servers. | 27/10/2026 | 27/10/2026 | [AWS Managed Microsoft AD](https://000095.awsfcaj.com/) |
| Wednesday | - Learned how to migrate virtual machines from an on-premises environment to AWS. <br> - Practiced preparing a virtual machine using VMware Workstation. <br> - Learned about and performed the steps involved in importing and exporting virtual machines with Amazon EC2 using AWS CLI and Amazon S3. | 28/10/2026 | 28/10/2026 | [AWS VM Import/Export](https://000014.awsfcaj.com/) |
| Thursday | - Practiced tagging EC2 instances and creating an IAM Role. <br> - Wrote a Lambda function in Python to automatically start and stop EC2 instances on a schedule. <br> - Learned how to configure Slack to trigger tasks and send EC2 instance status notifications. | 29/10/2026 | 29/10/2026 | [AWS Lambda](https://000022.awsfcaj.com/) |
| Friday | - Reviewed the knowledge and practical activities completed during Week 6, including: <br> + Amazon CloudFront and Lambda@Edge. <br> + AWS Managed Microsoft AD. <br> + AWS VM Import/Export. <br> + AWS Lambda. <br> - Updated the Week 6 internship worklog and the report on the event attended during Week 5 on the website. | 30/10/2026 | 30/10/2026 | [GitHub](https://github.com/QuangVy999/aws-quangvy-template) |

### Results Achieved in Week 6:

* Practiced creating a VPC, an EC2 instance, and an S3 bucket to prepare the resources required for the advanced CloudFront lab.
* Configured a CloudFront Distribution, Origin Group, Cache Behavior, Response Headers, and custom error pages. Through hands-on practice, I gained a better understanding of how content is cached at edge locations.
* Practiced creating a Lambda@Edge function and associating it with CloudFront, which helped me better understand the role of Lambda@Edge in content delivery.
* Gained a better understanding of the shared responsibility model, administrative permission groups, and how to deploy AWS Managed Microsoft AD. Practiced configuring EC2 instances to automatically join the domain and checking connectivity between servers.
* Learned how to prepare virtual machines using VMware Workstation and perform the steps involved in importing and exporting virtual machines with Amazon EC2 using AWS CLI and Amazon S3. Through this practice, I gained a better understanding of the process of migrating virtual machines from an on-premises environment to AWS.
* Created an IAM Role, tagged EC2 instances, and wrote a Lambda function in Python to automatically start and stop EC2 instances on a schedule.
* Gained a better understanding of how to configure Slack to trigger tasks and send EC2 instance status notifications. Through the Lambda lab, I understood how automating operational tasks can help reduce unnecessary costs.
* Reviewed the knowledge gained and updated the Week 6 internship worklog and the Week 5 event report on the website.