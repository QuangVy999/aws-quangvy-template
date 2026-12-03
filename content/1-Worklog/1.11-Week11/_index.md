---
title: "Week 11 Worklog"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

> **Note:** Tasks that have not yet been completed during Week 11 are marked as planned and will be updated after completion.

### Week 11 Objectives:

* Review, finalize, and submit the Workshop report on time.
* Learn about AWS Serverless Application Model (AWS SAM) and how to deploy serverless applications.
* Learn how to use Amazon Cognito to manage and authenticate application users.
* Learn how to combine Amazon SQS and Amazon SNS to process orders and send notifications.
* Gain a better understanding of how AWS services work together when building and developing serverless applications.

### Tasks in Week 11:

| Day | Tasks | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Monday | - Worked with team members to review and finalize the Workshop content. <br> - Reviewed the content of the internship reporting website. <br> - Submitted the Workshop report on time. | 30/11/2026 | 30/11/2026 | [Workshop](https://aws-quangvy-template.vercel.app/) |
| Tuesday | - Learned about AWS Serverless Application Model (AWS SAM) and how to use SAM templates to deploy serverless applications. <br> - Learned about the relationship between AWS SAM and AWS CloudFormation. <br> - Learned about and practiced the following tasks by following the instructions: <br> + Preparing the environment and necessary tools. <br> + Creating and modifying SAM templates. <br> + Creating an S3 bucket and deploying the frontend as a static website. <br> + Creating a DynamoDB table to store data. <br> + Developing and deploying Lambda functions to read, write, and delete data and resize images. <br> + Configuring API Gateway with GET, POST, and DELETE methods. <br> + Testing APIs using Postman. <br> + Integrating APIs with the frontend and testing application functionality. | 01/12/2026 | 01/12/2026 | [Serverless - Deploying Applications with SAM](https://000080.awsfcaj.com/) |
| Wednesday | - Visited the office for internship activities. <br> - Learned about Amazon Cognito and user authentication mechanisms in serverless applications. <br> - Learned how to add authentication functionality to the AWS SAM project from the previous lab. <br> - Learned about and practiced the following tasks by following the instructions: <br> + Creating and configuring a Cognito User Pool. <br> + Learning about Cognito App Clients, Client IDs, and Client Secrets. <br> + Adding Cognito parameters to the SAM template. <br> + Developing the Register Lambda function for user registration. <br> + Developing the Confirm Lambda function for email verification. <br> + Developing the Login Lambda function to authenticate users and return JWTs. <br> + Integrating Lambda functions with API Gateway. <br> + Testing the registration, email verification, and login workflows on the frontend. | 02/12/2026 | 02/12/2026 | [Serverless - Authentication with Amazon Cognito](https://000081.awsfcaj.com/) |
| Thursday | - Office visit as recorded in the internship journal. <br> - Planned to learn about Amazon Simple Queue Service (Amazon SQS) and Amazon Simple Notification Service (Amazon SNS). <br> - Learn how to combine these services to process orders and send notifications in a serverless application. <br> - Planned hands-on activities include: <br> + Preparing the frontend and backend environments. <br> + Creating an SQS queue to receive order information. <br> + Creating an SNS topic to send notifications. <br> + Creating an OrdersTable in Amazon DynamoDB. <br> + Developing the checkout_order Lambda function to receive orders. <br> + Developing the order_management Lambda function to manage orders. <br> + Developing the handle_order Lambda function to process orders. <br> + Developing the delete_order Lambda function to delete orders. <br> + Integrating Lambda functions with API Gateway. <br> + Learning how to send notifications to administrators when new orders are placed. <br> + Testing application functionality through the website interface. | 03/12/2026 | 03/12/2026 (Expected) | [Serverless - Processing Orders with SQS and SNS](https://000083.awsfcaj.com/) |
| Friday | - Planned to review the knowledge and practical activities covered during Week 11, including: <br> + Serverless - Deploying Applications with SAM. <br> + Serverless - Authentication with Amazon Cognito. <br> + Serverless - Processing Orders with SQS and SNS. <br> - Write and update the Week 11 internship worklog on the website. | 04/12/2026 | 04/12/2026 (Expected) | [GitHub](https://github.com/QuangVy999/aws-quangvy-template) |

### Results Achieved in Week 11:

* Worked with team members to review and finalize the Workshop content and internship reporting website, and submitted the report on time.
* Gained a better understanding of AWS SAM, how to create SAM templates, and how AWS SAM simplifies serverless application deployment through AWS CloudFormation.
* Practiced deploying the frontend as a static website on Amazon S3, creating a DynamoDB table, and developing Lambda functions to process application data and images.
* Practiced configuring API Gateway with GET, POST, and DELETE methods, testing APIs using Postman, and integrating APIs with the frontend.
* Became familiar with creating and configuring Amazon Cognito User Pools, App Clients, and Cognito parameters in SAM templates.
* Practiced developing Lambda functions for user registration, email verification, and login, while learning how to integrate them with API Gateway and test the authentication workflow on the frontend.
* Gained a better understanding of JWT-based authentication and how Amazon Cognito works with AWS Lambda and Amazon API Gateway in serverless applications.

### Expected Results for Remaining Tasks:

* Understand the role of Amazon SQS in receiving messages and Amazon SNS in sending notifications when new orders are placed.
* Learn how to create an SQS queue, an SNS topic, a DynamoDB table, and Lambda functions for receiving, managing, processing, and deleting orders.
* Learn how to integrate Lambda functions with API Gateway, send notifications to administrators, and test application functionality through the website interface.
* Reinforce the knowledge gained in previous weeks and gain a better understanding of how multiple AWS services can work together to build a serverless application.
* Review the knowledge and practical activities covered during Week 11 and update the internship worklog on the website.