---
title: "Proposal"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Cloud Library Management System

## Proposal for an AWS-Based Library Management and Online Reading System

### 1. Executive Summary

Cloud Library Management System is a group project proposed and developed during the First Cloud AI Journey (FCAJ) internship program. The system aims to combine physical book management with a digital library, allowing readers to search for and read books on the website while providing operational tools for authors, librarians, and administrators.

The project topic was discussed by the team in early October 2026. Within my assigned responsibilities, I was primarily responsible for data design and management, including identifying requirements, preparing and verifying book data, experimenting with local data storage, and organizing business data in Amazon DynamoDB. I also participated in integrating AWS storage and authentication services (Amazon S3 and Amazon Cognito), collaborating on source code integration, testing, troubleshooting, and updating the Cloud Library deployment. Other team members were responsible for specialized areas such as frontend, backend, testing, deployment, and the AI assistant. System integration was a collaborative effort by the entire team.

The solution uses React/Vite for the frontend; Node.js for business logic; Amazon Cognito for user registration, email verification, and login; Amazon DynamoDB for business data; and Amazon S3 for digital content files. The team explored and used AWS CLI and CloudFormation as part of the deployment approach. In the `final` release (29 November 2026), the website had a publicly accessible CloudFront URL, and the `cloud-library` stack was recorded with the `UPDATE_COMPLETE` status. The API was deployed through API Gateway and Lambda, while the Google Gemini assistant's API key was managed on the server side using AWS Secrets Manager. These are the team's collective integration results rather than outcomes solely attributable to my individual database responsibilities.

Team source code: [Cloud Library Management System, `final` branch](https://github.com/Tran-Tuyen-144/CloudLibraryManagementSystem/tree/final) · Website: [Cloud Library on CloudFront](https://d1l9tu0i42lvdu.cloudfront.net/). The evidence of my database-related work was cross-checked against the data and source code in the `final` branch.

### 2. Problem Statement

#### Current Problems

When book titles, physical book copies, and borrowing and return transactions are managed across multiple locations, checking book availability, processing reader requests, and reconciling data can be time-consuming. The need for remote reading, saving favorite books, and receiving user-submitted works also requires the system to store different types of data.

In addition, readers, authors, librarians, and administrators have different access permissions. Without a clear separation between authentication, authorization, business data, and file storage, the development process becomes more difficult to test and maintain.

#### The Solution

The team proposes the Cloud Library website with four main account roles: Reader, Author, Librarian, and Admin. Unauthenticated guests can access public content according to the system's policies. The proposed functional modules include:

- Searching for books, filtering by category, and viewing book details and author information.
- Reading online content by chapter or PDF, saving favorite books, and tracking reading progress.
- Submitting borrowing requests, processing returns, making reservations, renewing physical books, and checking the availability of book copies.
- Author registration, draft management, submission for review, and publication after approval.
- Managing the catalog, user information, library policies, and operational reports.
- Exploring automated due-date reminders and an assistant feature to support information searches.

Business data is stored in DynamoDB, while book cover images, PDFs, and chapter content are stored in Amazon S3 with appropriate storage configurations. Cognito authenticates user identities, while the application backend must verify permissions for each business operation.

#### Benefits and Return on Investment (ROI)

The solution aims to reduce manual data reconciliation, improve search capabilities, organize data systematically, and strengthen the team's cloud service integration skills. As this is a practical learning project, there is currently no quantitative data on time savings or revenue to calculate ROI. The evaluation of costs and benefits will be based on operational data, testing scope, and actual traffic volume.

### 3. Solution Architecture

#### System Architecture Diagram

![Cloud Library system architecture: AWS and Google Gemini](/images/5-Workshop/minh-chung-final/A01-architecture.png)

*Cloud Library Management System architecture for the `final` release.*

The diagram illustrates the deployment architecture of the `final` branch, including CloudFront, frontend S3, API Gateway, Lambda, Cognito, DynamoDB, content S3, CloudWatch, Google Gemini, and Secrets Manager. SES/EventBridge is part of a conditional due-date reminder workflow, and successful automated email delivery has not yet been confirmed. The basic workflow involves users interacting with the React interface, authenticating their accounts through Cognito, and calling APIs to process business operations. The backend uses DynamoDB to read and write data, combined with S3 when files need to be stored or retrieved. CloudFormation and AWS CLI support infrastructure deployment within the team's scope of work.

#### AWS Services Used

| Service | Role in Cloud Library | Evidence Status |
| --- | --- | --- |
| **Amazon DynamoDB** | Stores book data, library status, requests, user information, and business data | The `CloudLibraryWorkspace` table was created and its items were inspected |
| **Amazon S3** | Stores book cover images, PDFs, uploaded documents, and chapter content | Configured and explored the `assets/` and `chapters/` groups |
| **Amazon Cognito** | Manages User Pools, user registration, email verification, and login | Account workflows and the User Pool were checked |
| **AWS IAM** | Manages identities and access permissions for the team's AWS resources | Practiced; least-privilege permissions remain under review |
| **Amazon SES / EventBridge Scheduler** | Proposed solution for sending book return due-date reminders by email | Researched; automated email delivery requires separate verification |
| **AWS Lambda / API Gateway / CloudFront** | Executes backend logic, handles API requests, and delivers the website over HTTPS | The `cloud-library` stack was recorded with the `UPDATE_COMPLETE` status; the CloudFront website has a public URL |
| **AWS Secrets Manager / Google Gemini** | Stores server-side API keys and answers readers' questions | Documentation dated 28 November records question-and-answer testing on the CloudFront website |
| **Amazon CloudWatch** | Provides logging and monitoring for the Lambda API | Log groups and log events were recorded in the AWS Console |
| **AWS CLI / CloudFormation** | Supports resource management and configuration-based infrastructure deployment | The `cloud-library` stack was updated and cross-checked in the AWS Console |

#### Component Design

- Frontend: React/Vite displays the book catalog, reading area, favorites, management sections, and author sections.
- Authentication: Cognito User Pool handles registration requests, email verification, and login.
- Backend: Node.js processes book-related requests, account management, borrowing and returns, manuscripts, and authorization.
- Database: DynamoDB stores structured data to support business queries.
- Storage: S3 stores objects that are retrieved according to appropriate access policies.
- Content sources: Standard Ebooks was selected by the team as a source of public-domain editions for the English-language book catalog, alongside works submitted by authors.

#### Database Design with Amazon DynamoDB

During the initial stage, I prepared sample data using JSON and Node.js, then experimented with CRUD operations using DynamoDB Local. On 11 November 2026, the team created the `CloudLibraryWorkspace` table in the `ap-southeast-1` Region, using string keys `PK` (Partition Key) and `SK` (Sort Key).

On 29 November 2026, a Query in the AWS Console with `PK = LIBRARY` and a condition specifying that `SK` begins with `books#` returned 16 book items, including archived or hidden books, among which were titles from Standard Ebooks. The table had an Active status, On-demand capacity mode, and an estimated total of 834 items displayed in the console. Point-in-time recovery (PITR) for the `CloudLibraryWorkspace` table was Off at the time the screenshot was captured. Therefore, the table should not be described as having point-in-time recovery enabled. Book data belongs to the `PK = LIBRARY` key group, with sort keys prefixed by `books#`, such as `books#aws-foundations`. This organization allows different groups of items to be stored in the same table and queried using appropriate key pairs. Access patterns should continue to be reviewed, including the distinction between Query and Scan, as well as data consistency when updating borrowing and return transactions or changing manuscript statuses.

### 4. Technical Implementation

#### Implementation Phases

| Phase | Activities | Internship Journal Reference |
| --- | --- | --- |
| Project initiation | Analyzing roles, functions, book sources, and assigning responsibilities | 05–10 October 2026 |
| Data design | Preparing JSON data, book import scripts, account models, and business data models | 12–17 October 2026 |
| Local experiments | Using DynamoDB Local, performing CRUD operations, and discussing API structure | 19–24 October 2026 |
| Account integration | Exploring Cognito and testing registration, email verification, login, and favorites | 26–31 October 2026 |
| AWS resources | Configuring DynamoDB, S3, access permissions, and organizing documents | 09–21 November 2026 |
| Integration and reporting | Testing the application, reviewing data, writing blog posts, and preparing the Workshop | 23–28 November 2026 |
| Final testing | Reviewing business workflows, recording issues, and preparing for handover | Planned for 30 November–12 December 2026 |

#### Technical Requirements

The development environment uses Node.js, npm, React/Vite, and appropriate configuration files. Connecting to DynamoDB and S3 requires the correct AWS Region, resource names, and appropriately scoped IAM permissions. Authentication credentials and secret keys must be stored in protected configurations and must not be committed to public source code repositories.

For files submitted by authors, the system must verify the uploader's permissions, file type, and review status. Files that have not been approved should not be published automatically. The backend must verify user identities when processing operations that require authorization and check book statuses before updating transactions.

### 5. Timeline & Milestones

#### Project Timeline

The timeline is based on the progress recorded in the internship journal. Activities from September to November 2026 represent recorded learning, design, and integration work. Activities scheduled for December 2026 are currently planned and do not represent confirmed results.

| Period | Main Focus | Relevant Evidence |
| --- | --- | --- |
| 21 September–03 October | AWS fundamentals, IAM, MFA, and AWS Credits | Worklog Weeks 1–2, lab screenshots |
| 05–24 October | Cloud Library, data design, and DynamoDB Local | Worklog Weeks 3–5, GitHub, data structures |
| 26 October–07 November | Integration, authentication, and research into S3 and supporting services | Worklog Weeks 6–7 |
| 09–21 November | DynamoDB on AWS, S3, Cognito, and functional testing | Worklog Weeks 8–9, AWS Console screenshots |
| 23–28 November | Overall system integration, blog posts, and bilingual Workshop | Worklog Week 10, website content |
| 30 November–12 December | Additional testing, handover, and reporting | Planned activities in Worklog Weeks 11–12 |

### 6. Budget Estimation

#### Infrastructure Costs

The internship team received guidance on applying for AWS Credits worth USD 200. This amount represents the credit limit recorded in the internship journal rather than the amount actually spent on the project. To prepare an accurate estimate, service types, configurations, request volumes, storage capacity, and network data transfer volumes need to be entered into the [AWS Pricing Calculator](https://calculator.aws/).

According to the AWS Budgets screenshot captured on 29 November 2026, the team created a budget named `CloudLibrary-Total-50USD` with a budget amount of USD 50 for the period from 22 November to 22 December 2026. At the time the screenshot was captured, the interface recorded USD 0.21 in costs counted against the budget and a forecasted cost of USD 0.89. These figures represent the AWS Budget values for the specified period, not the final settled cost of the entire project. The budget email notification showed 0 out of 1 email addresses verified, indicating that recipient verification is required to receive alerts.

#### AWS Pricing Calculator Estimate

The team prepared an estimate based on a demonstration-scale configuration and hypothetical monthly request volumes. The Calculator screenshot shows six services with successfully calculated estimates:

| Service | Main Usage Assumption | Estimated Cost (USD/month) |
| --- | --- | ---: |
| Amazon CloudFront | 10 GB of outbound data transfer, 100,000 HTTPS requests | 1.32 |
| AWS Lambda | 100,000 requests, 30,000 GB-seconds | 0.42 |
| Amazon S3 | 10 GB of storage, estimated PUT/GET requests | 0.26 |
| Amazon API Gateway | 100,000 HTTP API requests | 0.13 |
| Amazon SES | 1,000 emails sent | 0.10 |
| Amazon DynamoDB | 1 GB of data, estimated read/write requests | 0.02 |
| **Total for six services** | | **2.25** |

![AWS Pricing Calculator screenshot showing six services and estimated Cloud Library costs, with the account column hidden.](/images/5-Workshop/minh-chung-final/A18-pricing-calculator-cloud-library.png)

*AWS Pricing Calculator evidence captured on 29 November 2026. The AWS account number column was hidden before public sharing.*

Limitations of the estimate: USD 2.25 per month is only an estimated cost based on the configurations entered into the Calculator. It is not an actual AWS bill and does not represent the total operating cost of the entire system. Amazon Cognito still shows the `Configure` status in the screenshot, so its cost has not been successfully calculated. CloudWatch, EventBridge Scheduler, AWS Secrets Manager, and Google Gemini usage costs have also not been included in this total. Actual costs may vary depending on usage, pricing benefits, Free Tier, and AWS Credits. The USD 50 budget is a monitoring and alerting threshold and does not automatically prevent additional charges.

#### Cost Control Measures

Set appropriate budgets and alerts, avoid creating duplicate resources, use configurations suitable for demonstration-scale requirements, minimize unnecessary Scan operations in DynamoDB, manage S3 storage capacity, and clean up unused experimental resources after recording demonstrations. Do not delete tables or buckets shared by the team when conducting the Workshop or completing hands-on labs.

### 7. Risk Assessment

#### Risk Matrix

| Risk | Impact | Planned Mitigation |
| --- | --- | --- |
| Excessively broad IAM permissions or exposed credentials | Unauthorized access and resource modifications | Apply the principle of least privilege, use MFA, and maintain separate protected configurations |
| Inappropriate DynamoDB key or query design | Excessive data reads and limited scalability | Define access patterns and test Query operations using PK/SK |
| Unintentional public exposure of S3 files | Disclosure of content or author documents | Maintain Block Public Access and review policies and access permissions |
| Inconsistency between files and book information | Broken book cover images or reading chapters | Verify object key references and upload workflows |
| Incorrect borrowing, return, or manuscript statuses | Incorrect inventory or publication records | Test state transitions and ensure consistent updates |
| AWS usage exceeding available AWS Credits | Unexpected charges | Monitor Billing and Budgets, and clean up experimental resources |

#### Mitigation Strategies

The team prioritizes a clear data model, backend authorization, data verification after each operation, and recording issues on GitHub or in testing documentation. Digital content is checked for file formats and access permissions. Deployment environments and implementation stages must be cross-checked against evidence from actual system execution.

#### Contingency Plans

When infrastructure or AWS configuration issues occur, the team can use a local environment to isolate problems and verify application logic before updating the cloud environment again. Only non-sensitive sample data should be used for demonstrations or video recordings. Features that have not been thoroughly tested should be clearly identified as requiring further completion.

### 8. Expected Outcomes

#### Technical Improvements

The expected product should have consistently organized book and account data, with reading, favorites, and business management workflows operating according to appropriate user roles. File data and metadata should be separated according to their intended purposes. AWS deployment should be documented in sufficient detail to allow the team to review, reproduce, and hand over the system.

#### Proposed Demo Scenarios

1. Open the Cloud Library catalog and view book information.
2. Check the corresponding record in the `CloudLibraryWorkspace` table (`PK = LIBRARY`, with `SK` prefixed by `books#`).
3. Cross-check book cover images and documents in S3, and try reading a book online.
4. Sign in through Cognito, save a favorite book, and verify that it remains saved after signing in again.
5. If suitable accounts and data are available, demonstrate an additional manuscript management or borrowing and return workflow.

Detailed hands-on instructions and the designated section for adding the demonstration video are available in [Section 5: Workshop](../5-workshop/).

#### Long-term Value

Cloud Library can be further developed to improve reporting, due-date reminders, content copyright management, and scalability. The AI assistant, which is handled by another team member, has documented evidence of Google Gemini answering questions on the website on 28 November 2026. However, its overall quality and accuracy still require separate evaluation. At the time of writing this proposal, the team does not yet have load testing data or a comprehensive security assessment to report large-scale operational results.

Status update (29 November 2026): Evidence is available for the CloudFront website, CloudFormation stack, DynamoDB data, S3, Cognito, and screenshots of business interface testing. Actual SES email delivery, load testing, and in-depth security assessments still require separate validation.

Deliverables: project source code, architecture description, data model, test interface, testing documentation, and hands-on instructions in the Workshop.