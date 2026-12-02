---
title: "Blog 2"
date: 2026-11-27
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---

# Exploring Amazon Cognito and Its Application in User Authentication for the <br> Cloud Library Management System

## 1. Overview of Amazon Cognito

Amazon Cognito is an AWS service that supports identity management, user authentication, and access control for web and mobile applications.

Instead of building an entire authentication system from scratch, developers can use Amazon Cognito to implement various features, including:

- User registration.
- Sign-in and sign-out.
- Contact information verification.
- Password recovery.
- User identity management.
- Multi-Factor Authentication (MFA).

Using a managed authentication service helps developers reduce the workload associated with building and maintaining user account systems, allowing them to focus more on the application's business functionality.

### Basic Components of Amazon Cognito

- **User Pools:** Manage user accounts and support user registration, sign-in, and authentication.

- **Identity Pools:** Provide temporary AWS credentials that allow applications to access AWS resources according to configured permissions.

Within the scope of the Cloud Library project, I focused on learning and using **Amazon Cognito User Pools** to support the development of user account features.

## 2. User Pool and App Client

When configuring Amazon Cognito, the first two components I needed to understand were User Pool and App Client.

### 2.1. User Pool

A User Pool is a user directory that manages the accounts of application users.

Depending on the configuration, users can register using their email addresses, verify their accounts, and sign in using supported authentication methods.

Some key features of User Pools include:

- Managing user account information.
- Supporting user registration and sign-in.
- Verifying email addresses or phone numbers.
- Configuring password policies.
- Supporting Multi-Factor Authentication.
- Providing tokens after successful user authentication.

For Cloud Library, the User Pool plays an important role in managing user identities and authenticating users when they access the system.

### 2.2. App Client

An App Client is a configuration that allows an application to connect to a User Pool.

It defines the authentication methods and related settings that an application can use when interacting with Amazon Cognito.

Some important settings to consider when configuring an App Client include:

- App Client ID.
- Supported authentication flows.
- Token validity periods.
- Client Secret, if required by the application type.
- Callback URL and Sign-out URL when using OAuth flows or Cognito managed login.

For web applications running directly in a browser, it is important to understand that the frontend cannot securely store a Client Secret in the same way as a server-side application.

Therefore, applications that cannot securely protect a Client Secret should use a public client without a Client Secret.

This is one of the important considerations when integrating Amazon Cognito with a frontend application.

### 2.3. Configuration Process in Cloud Library

In the Cloud Library project, I created a User Pool and an App Client in the AWS Asia Pacific (Singapore) Region – `ap-southeast-1`, and then used this configuration to test the system's user account features.

Through this configuration process, I gained a better understanding of how applications connect to a managed authentication service on AWS. I also recognized the importance of selecting appropriate settings based on application requirements.

## 3. Applying Amazon Cognito to Cloud Library

Cloud Library Management System is an online library system that supports multiple user groups, including:

- Reader.
- Author.
- Librarian.
- Administrator.

Each user group has different functions and responsibilities. Therefore, in addition to managing account information, the system requires an authentication mechanism to identify users accessing the application.

During the project development process, I practiced and tested the following basic features.

### 3.1. User Registration

Users enter the required information through the Cloud Library registration interface.

The application sends a registration request to Amazon Cognito to create a user account within the User Pool.

Using Amazon Cognito helps reduce the workload associated with managing user credentials and passwords.

### 3.2. Email Verification

After registration, users must complete the email verification process according to the system configuration.

This process helps confirm that users have access to the email addresses used during account registration.

During my practical testing, I tested the verification code input interface and the account verification process before signing in.

Through this experience, I gained a better understanding of the steps required to complete the user registration process using Amazon Cognito.

### 3.3. User Sign-in

Once an account has been confirmed, the user can sign in to Cloud Library.

When valid credentials are provided and the authentication process is completed, Amazon Cognito returns the corresponding tokens based on the configured authentication flow.

The application can use the authentication results to manage user sessions and help protect features that require users to be authenticated.

### Illustrative Authentication Workflow

1. The user enters their credentials through the application interface.
2. The application sends an authentication request to Amazon Cognito.
3. Amazon Cognito verifies the user's credentials.
4. If authentication is successful, Amazon Cognito returns the corresponding tokens.
5. The application uses the authentication results to manage the user session.
6. When accessing protected APIs, the system must validate the token and verify the user's permissions to perform the requested operation.

This illustrative workflow helped me better understand how Amazon Cognito interacts with an application during the user authentication process.

### 3.4. Token Types in Amazon Cognito

One of the important concepts when learning about Amazon Cognito is understanding how tokens work.

After users successfully complete an appropriate authentication flow, Amazon Cognito User Pools can provide the following types of tokens:

| Token Type | Purpose |
|---|---|
| ID Token | Contains information about the user's identity and attributes. |
| Access Token | Contains access-related information and scopes and can be used to access protected APIs. |
| Refresh Token | Used to obtain new ID Tokens and Access Tokens without requiring users to sign in again, provided that the Refresh Token remains valid. |

During my study, I realized that each type of token has a different role in managing user identities, authentication sessions, and access permissions.

For Cloud Library, understanding how tokens work provides a foundation for further exploring API protection and features that require authentication.

In addition, tokens must be carefully managed and protected to reduce the risk of unauthorized use.

### 3.5. Combining Amazon Cognito and Amazon DynamoDB

In Cloud Library, Amazon Cognito is responsible for user authentication, while Amazon DynamoDB is used to store application business data.

For example, when a user adds a book to their favorites list, the system must associate that operation with the correct user account.

During my testing, I verified that the favorites list was successfully stored and confirmed that the data remained available after signing out and signing back in.

Through this experience, I gained a better understanding of the different responsibilities of an authentication service and a database within the same application.

### Separation of Responsibilities Between the Two Services

| AWS Service | Role in the System |
|---|---|
| Amazon Cognito | Manages user identities and authentication. |
| Amazon DynamoDB | Stores business data, such as book information and users' favorites lists. |

Another concept I explored was the `sub` attribute in Amazon Cognito.

This attribute is a unique and stable identifier for each user within a User Pool.

One possible architectural approach is to use the `sub` identifier to associate user accounts with business data stored in Amazon DynamoDB, such as:

- Favorite book lists.
- Reading history.
- Information about books submitted by authors.
- Other account-related business data.

Using a stable identifier helps the system manage relationships between user accounts and business data more consistently.

This is also an architectural approach that I would like to explore further for potential application within the Cloud Library system.

## 4. Understanding the Difference Between Authentication and Authorization

One important concept I realized when developing a system with multiple user roles is the distinction between Authentication and Authorization.

Although these two concepts are related, they serve different purposes in application security.

### 4.1. Authentication

Authentication is the process of verifying a user's identity.

In simple terms, Authentication helps the system answer the following question:

**Who is accessing the system?**

For example, when a user signs in using an email address and password, Amazon Cognito helps verify the credentials to establish the user's identity.

### 4.2. Authorization

Authorization is the process of determining which resources an authenticated user is allowed to access and which operations they are permitted to perform within the system.

Authorization helps the system answer the following question:

**What is the user allowed to do?**

For example, in Cloud Library:

| User Role | Functions |
|---|---|
| Reader | Browse books and add books to a favorites list. |
| Author | Submit books for review and approval. |
| Librarian | Perform library management operations. |
| Administrator | Perform system administration tasks. |

Amazon Cognito supports the authentication process and provides user identity information.

However, business-level authorization rules must still be properly enforced by the application and backend. Authorization cannot rely solely on hiding or displaying features in the user interface.

### 4.3. User Pool Groups

While exploring Amazon Cognito further, I learned that User Pools also support a Groups feature for organizing users into different groups.

For Cloud Library, this is a feature that could be further explored to support the management of user groups such as:

- Reader.
- Author.
- Librarian.
- Administrator.

User group information can be included in the `cognito:groups` claim within the ID Token and Access Token.

The application or backend can use this information as part of the authorization process.

However, belonging to a particular group does not automatically mean that a user is authorized to perform every operation associated with that group. The backend must still enforce business rules and verify access permissions for specific resources.

Through these concepts, I understood that **successful authentication does not mean that a user has unrestricted access to the entire system.**

This is an important concept when developing applications with multiple user groups and different security requirements.

## 5. Challenges and Lessons Learned

When I first started learning about Amazon Cognito, I needed time to understand the differences between components such as User Pool and App Client, as well as the steps involved in account verification.

In addition, connecting the registration and sign-in interfaces to AWS required careful verification of configuration settings and an understanding of how the application handles authentication responses.

### 5.1. Challenges During the Learning Process

Some important concepts I needed to understand while learning about Amazon Cognito included:

- Distinguishing the roles of User Pool and App Client.
- Understanding the user registration and account verification processes.
- Verifying configuration settings when connecting the application to Amazon Cognito.
- Understanding how the application manages user authentication states.
- Distinguishing the functions of different token types.
- Understanding the differences between authentication and authorization.

These concepts helped me realize that integrating an authentication service involves more than simply enabling users to sign in successfully. It also requires consideration of the entire user account lifecycle.

### 5.2. Key Considerations from My Study of Amazon Cognito

Through my learning and practical experience, I identified several important considerations:

- Clearly define registration and authentication methods from the beginning.

- Select User Pool and App Client configurations that are appropriate for the application type.

- Thoroughly test the entire process, including registration, email verification, sign-in, and sign-out.

- Avoid storing user passwords in business data tables.

- Do not use a Client Secret in frontend applications that cannot securely protect it.

- Clearly distinguish user authentication from access permission verification.

- Do not expose sensitive information such as passwords, tokens, or Client Secrets in publicly accessible source code.

- When developing features that require authentication, the backend must validate tokens and verify the user's permissions to perform the requested operations.

- Consider token signatures, expiration times, issuers, and relevant claims when validating tokens.

- Do not rely solely on hiding or displaying features in the user interface to enforce authorization.

An important lesson I learned is that user account features should be tested as a complete workflow rather than only verifying whether users can sign in successfully.

Through my practical experience, I also realized that using a managed authentication service such as Amazon Cognito helps reduce implementation workloads. However, developers are still responsible for proper configuration, access management, and application security.

## 6. Conclusion

Amazon Cognito is an AWS service that supports identity management and user authentication for web and mobile applications.

Through my study and practical experience with Amazon Cognito, I realized that using a managed authentication service helps reduce the effort required to independently build and maintain a user account system.

For the Cloud Library Management System project, Amazon Cognito is an important component in the development of user account features.

Through this learning and practical experience, I gained additional knowledge about:

- The role of Amazon Cognito in web applications.
- How to configure User Pools and App Clients.
- User registration, email verification, and sign-in workflows.
- The roles of different token types in authentication.
- The differences between Authentication and Authorization.
- How Amazon Cognito can be combined with Amazon DynamoDB.
- Important considerations in identity management and application security.

In addition to learning how to configure User Pools and App Clients, I gained a better understanding of the differences between authentication, authorization, and business data management.

In the future, I would like to further explore token mechanisms, User Pool Groups, access permission verification, and API protection when integrating Amazon Cognito into real-world applications.

**I hope this article provides useful insights for those who are new to Amazon Cognito and interested in applying this service to web development projects, while also helping them understand the important considerations involved in building user authentication systems on cloud computing platforms.**

## 7. References

- [Amazon Cognito – AWS](https://aws.amazon.com/cognito/)

- [Amazon Cognito User Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)

- [Amazon Cognito User Pool App Clients](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html)

## 8. Evidence of Knowledge Sharing with the Community

After studying and gaining practical experience with Amazon Cognito in the Cloud Library Management System project, I summarized the knowledge and experience I had acquired into an article and shared it with the AWS Study Group – First Cloud Journey community.

Sharing this article helped me reinforce my knowledge of user authentication, improve my ability to communicate technical concepts, and develop my independent learning skills throughout the internship.

It also provided an opportunity to share the knowledge I had gained with people studying and working in the field of cloud computing.

### Supporting Images

![overview](/images/3-Blog/Blog2/Blog1.jpg)

![overview](/images/3-Blog/Blog2/Blog2.jpg)

![overview](/images/3-Blog/Blog2/Blog3.jpg)

![overview](/images/3-Blog/Blog2/Blog4.jpg)

### Published Article

- **Platform:** Facebook.
- **Community:** AWS Study Group – First Cloud Journey.
- **Topic:** Exploring Amazon Cognito and Its Application in User Authentication for the Cloud Library Management System.
- **Article Link:** [View the article on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2349109312520694/?rdid=ZYnH7TNOLWm64Cin#)
