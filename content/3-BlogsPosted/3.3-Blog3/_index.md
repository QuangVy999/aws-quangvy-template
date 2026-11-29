---
title: "Blog 3"
date: 2026-11-27
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---

# Exploring AWS Amplify: Architectural Insights and Practical Considerations

## 1. Overview of AWS Amplify

### 1.1. What Exactly Is AWS Amplify?

Simply put, AWS Amplify is a set of tools and a platform that supports the development, integration, and deployment of full-stack web and mobile applications on AWS.

AWS Amplify is not an infrastructure system that operates independently of AWS. Instead, it leverages familiar AWS services such as Amazon S3, Amazon CloudFront, Amazon Cognito, Amazon DynamoDB, and AWS Lambda.

Rather than manually configuring each service and establishing IAM permissions between different components, AWS Amplify simplifies these processes through a unified platform, allowing frontend and mobile developers to build and deploy applications more quickly.

### 1.2. Differences Between AWS Amplify Gen 1 and Gen 2

While exploring AWS documentation, I learned that AWS Amplify has two generations: Gen 1 and Gen 2. The fundamental differences between these generations lie in their approaches to application development, configuration, and deployment.

#### Amplify Gen 1

- Primarily uses interactive commands through the Amplify CLI or the Amplify Studio interface.
- Automatically generates AWS CloudFormation templates to provision the required AWS resources.

#### Amplify Gen 2

- Adopts a code-first development approach based on the AWS Cloud Development Kit (AWS CDK).
- Backend components such as Auth, Data, Storage, and Functions are defined directly using TypeScript.
- Each team member can use a dedicated Cloud Sandbox environment for development and testing, minimizing the impact on other team members' environments.

## 2. AWS Amplify Architecture

Through my study of the architectural diagram, I found that the operation of AWS Amplify can be divided into two main workflows: the developer's application deployment workflow and the user's application access workflow.

### 2.1. Application Deployment Workflow

The application deployment process using AWS Amplify can be described as follows:

1. Developers write source code using Visual Studio Code and execute `git push` to upload the code to GitHub.
2. GitHub sends a notification to AWS Amplify through a Webhook.
3. AWS Amplify automatically retrieves the updated source code, installs dependencies, and builds the application according to the configured build settings, using commands such as `npm ci` and `npm run build`.
4. Once the build and deployment processes are completed, the application is deployed to the hosting environment and becomes accessible through HTTPS.

One feature that I found particularly useful while exploring AWS Amplify Hosting is the **Atomic Deploy** mechanism.

This mechanism ensures that a new version of the website becomes available only after the deployment process has been completed successfully.

If the deployment fails, the previously running version of the website is not replaced by an incomplete deployment, helping minimize service interruptions.

### 2.2. User Application Access Workflow

When users access a website, an application architecture using AWS Amplify may consist of two main components: Amplify Hosting and Amplify Backend.

#### Amplify Hosting

Amplify Hosting is responsible for deploying and delivering website content to users through a global Content Delivery Network (CDN).

The service supports the deployment of various application types, including:

- Single Page Applications (SPA): React and Vue.
- Server-Side Rendering (SSR) applications: Next.js and Nuxt applications with compatible configurations.

#### Amplify Backend

Amplify Backend supports the development and integration of essential application components.

| Component | Function | AWS Service |
|---|---|---|
| Authentication | Manages user identities, registration, sign-in, and JWT issuance. | Amazon Cognito |
| Storage | Stores images, PDF files, and documents. | Amazon S3 |
| Database | Stores and manages application data with flexible scalability. | Amazon DynamoDB |
| Functions | Executes event-driven server-side application logic. | AWS Lambda |

## 3. Common Misconceptions and Practical Considerations

While learning about AWS Amplify, I identified several aspects that may cause confusion for developers who are new to the platform.

### 3.1. Using Amplify Hosting Does Not Require Amplify Backend

Amplify Hosting and Amplify Backend can be used independently.

Developers can use Amplify Hosting exclusively to deploy the frontend of an application, similar to hosting platforms such as Vercel or Netlify.

Meanwhile, the application can connect to a backend built using independently configured AWS services, such as:

- Amazon Cognito.
- Amazon API Gateway.
- AWS Lambda.
- Amazon DynamoDB.
- Amazon S3.

Additionally, applications can connect to backend systems deployed outside AWS.

### 3.2. The 404 Error When Refreshing an SPA Page

After deploying a Single Page Application (SPA), such as React or Vue, the homepage may work normally.

However, when users navigate to a specific route, such as `/books/123`, and refresh the page by pressing F5, the system may return a `404 Not Found` error.

This occurs because the server cannot find a corresponding resource for the requested path, while navigation between pages in an SPA is handled on the client side.

To resolve this issue, developers can perform the following steps:

1. Access the AWS Amplify Console.
2. Select **Hosting**.
3. Navigate to **Rewrites and redirects**.
4. Add a `200 (Rewrite)` rule to redirect appropriate SPA routes to `/index.html`.

### 3.3. Be Careful with Frontend Environment Variables

The AWS Amplify Console provides an **Environment variables** section that allows developers to configure necessary information, such as API endpoints or Amazon Cognito identifiers.

However, environment variables beginning with `VITE_` or `NEXT_PUBLIC_` may be included in the client-side source code when used within the application.

Therefore, sensitive information must not be stored in publicly exposed frontend environment variables, including:

- AWS Access Key ID.
- AWS Secret Access Key.

This is an important security consideration that developers should pay particular attention to during application development and deployment.

### 3.4. When Should Alternatives to AWS Amplify Be Considered?

AWS Amplify simplifies application development and deployment.

However, in certain situations, manually configuring and integrating individual AWS services may provide greater control and customization.

Some examples include:

- Systems requiring advanced network customization with complex Amazon VPC architectures.
- Systems using microservices architectures on Kubernetes (Amazon EKS).
- Systems requiring detailed Amazon CloudFront cache policies or AWS WAF security configurations beyond the capabilities supported by Amplify Hosting.

In these situations, independently integrating AWS services may provide developers with greater flexibility and control over infrastructure design, configuration, and management.

## 4. Conclusion

AWS Amplify does not replace the need to understand and master core AWS services. However, it can significantly reduce the time required to transform source code into a working application on a cloud computing platform.

Through my study of the workflow from `git push` to Amplify Hosting and the integration with underlying backend components, I gained a better understanding of the application deployment process on AWS.

Furthermore, understanding the architecture of AWS Amplify not only makes application deployment more convenient but also supports future system scalability and the separation of infrastructure components as the system evolves.

**I hope this article provides useful insights for those who are learning about AWS Amplify and helps them understand the important considerations when using this platform in real-world applications.**

## 5. Evidence of Knowledge Sharing with the Community

After studying and independently researching AWS Amplify, I summarized the knowledge I had acquired into an article and shared it with the AWS Study Group – First Cloud Journey community.

### Supporting Images

![overview](/images/3-Blog/Blog3/Blog1.jpg)

### Published Article

- **Platform:** Facebook.
- **Community:** AWS Study Group – First Cloud Journey.
- **Topic:** Exploring AWS Amplify: Architectural Insights and Practical Considerations.
- **Article Link:** [View the article on Facebook](https://www.facebook.com/groups/660548818043427/my_posted_content)
