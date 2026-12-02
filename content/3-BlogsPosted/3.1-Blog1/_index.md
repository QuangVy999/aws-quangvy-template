---
title: "Blog 1"
date: 2026-11-27
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Exploring Amazon S3 and Its Application in Storing Documents and Book Images in the <br> Cloud Library Management System

## 1. Overview of Amazon S3

Amazon S3 (Amazon Simple Storage Service) is an object storage service provided by AWS. It allows users to store and retrieve various types of data, including images, PDF documents, videos, backup files, and other digital content.

Amazon S3 is designed to provide flexible scalability, high data durability, and a pay-as-you-go pricing model.

Unlike databases that are used to manage structured information, Amazon S3 focuses on storing and managing data as objects.

### Basic Concepts of Amazon S3

- **Bucket:** A container used to store objects. When using Amazon S3, a bucket is required to store files.

- **Object:** Data stored within a bucket, such as a PDF document or a book cover image. Each object consists of the actual data and its associated information (Metadata).

- **Object Key:** A unique identifier for an object within a bucket.

For example, files in a library management system can be organized using object keys such as:

    books/covers/book001.jpg
    books/pdfs/book001.pdf
    authors/submissions/book002.pdf

This is an illustrative example of how object keys can be organized when applying Amazon S3 to an online library management system.

- **Storage Class:** Amazon S3 provides multiple storage classes to accommodate different access requirements and optimize costs. The selection of an appropriate storage class should be based on access frequency, storage duration, and data retrieval requirements.

## 2. File Storage Requirements in Cloud Library

Cloud Library Management System is a team project designed to build a library management system that allows users to read books online.

During the process of studying and working on the project, I realized that the data within the system could be divided into two main categories.

### Book Information

This includes:

- Book ID.
- Book title.
- Author.
- Category.
- Description.
- Other business-related information.

These types of data can be managed using Amazon DynamoDB.

### File-Based Data

This includes:

- Book cover images.
- PDF documents.
- Documents submitted by authors.
- Other files uploaded during system usage.

For the second category, Amazon S3 is a suitable storage solution to explore because it is designed to manage objects rather than business data records.

Separating book information from file content also helps establish clearer responsibilities between system components while facilitating future system management and scalability.

## 3. Combining Amazon S3 and Amazon DynamoDB

A suitable architectural approach for Cloud Library is to use Amazon DynamoDB to store business data and Amazon S3 to store files associated with books.

Amazon DynamoDB has a maximum item size limit of **400 KB**. Therefore, for large files such as images or PDF documents, using Amazon S3 for file storage and DynamoDB for storing file references is a suitable architectural approach.

### Illustrative Workflow

For example, when a new book is added to the system:

1. The book cover image or PDF document is uploaded to Amazon S3.
2. The system records the object key or file reference.
3. Book information and its corresponding file reference are stored in Amazon DynamoDB.
4. When a user opens the book details page, the application retrieves the book information from DynamoDB.
5. The application uses the file reference to retrieve and display the appropriate content based on the user's access permissions.

With this architectural approach, DynamoDB does not need to directly store the entire binary content of PDF documents or book cover images.

### Benefits of Combining the Two Services

- Separates storage responsibilities between services.
- Avoids storing large files directly in DynamoDB.
- Provides a clearer approach to managing book information and file content.
- Facilitates future storage scalability.
- Supports access control for different categories of data.

While working on the Cloud Library project, I had the opportunity to inspect book data stored in DynamoDB tables and observe how the application interface displayed the book catalog.

This experience encouraged me to further explore the role of an object storage service such as Amazon S3 in managing file-based data.

Based on the knowledge I gained, I realized that combining Amazon S3 and Amazon DynamoDB is a suitable approach to explore for storing documents and book images within the Cloud Library system.

## 4. Managing PDF Documents and Book Cover Images

In an online library application, book cover images and reading materials may have different access requirements.

### 4.1. Book Cover Images

Book cover images are commonly used when displaying book catalogs or book details pages.

If stored in Amazon S3, the application can use references to the corresponding objects to retrieve and display these images.

For content that is allowed to be publicly accessible, Amazon CloudFront can also be explored as a solution for delivering content to users more efficiently while maintaining control over direct access to Amazon S3.

### 4.2. PDF Documents

Unlike book cover images, some PDF documents may require users to log in or meet specific access conditions before reading.

Therefore, while researching document storage using Amazon S3, I realized that access management should be carefully considered rather than allowing all users to download files directly by default.

One possible solution to explore is using presigned URLs to grant temporary access to documents after the system verifies the user's permissions.

### 4.3. Files Submitted by Authors

Cloud Library includes a feature that allows authors to submit books for review and approval.

Files awaiting approval should be managed separately to prevent documents from becoming publicly accessible before they are approved.

One possible architectural approach is to store these documents in a private storage area and grant access only to authorized system components or users.

Once a document has been approved, the system can update its status and grant appropriate access permissions according to the library's policies.

## 5. Data Security in Amazon S3

During my study of Amazon S3, I realized that access management is a particularly important consideration.

Successfully storing files alone is not enough to ensure system security. Developers must also determine who is authorized to access the data, which operations they are permitted to perform, and how long those permissions remain valid.

### 5.1. Block Public Access

Amazon S3 provides a mechanism called **Block Public Access**, which helps prevent unintended public access to stored resources.

For a library management system, especially when dealing with restricted documents or files awaiting approval, maintaining appropriate security configurations is essential.

### 5.2. IAM Policies and Bucket Policies

IAM Policies and Bucket Policies are mechanisms that help manage access permissions for Amazon S3 resources.

These policies determine which identities or system components are authorized to perform operations such as:

- Uploading files to a bucket.
- Retrieving and reading objects.
- Deleting objects.
- Listing objects within a bucket.

When configuring access permissions, it is important to follow the **Principle of Least Privilege**, which means granting only the permissions necessary to perform a specific task.

### 5.3. Presigned URL

A presigned URL is a mechanism for granting temporary access to a specific object without making the entire bucket publicly accessible.

For example, in an online library management system:

1. A user logs in to the system.
2. The user requests access to a PDF document.
3. The backend verifies the user's access permissions.
4. If the user is authorized, the backend generates a presigned URL.
5. The user uses the URL to access the document within the permitted time period.

However, presigned URLs must be handled carefully because anyone who possesses a valid URL can exercise the access permissions granted by that URL.

Therefore, it is important to configure an appropriate expiration time and avoid sharing the URL with unauthorized individuals.

### 5.4. Data Encryption

Amazon S3 automatically encrypts newly stored objects.

In addition to the default encryption mechanism using Amazon S3-managed keys (SSE-S3), AWS also supports other encryption options, such as SSE-KMS, to meet different security and key management requirements.

Through these concepts, I realized that successfully uploading files to Amazon S3 is only the first step. Developers must also consider how users access files, the scope of granted permissions, and appropriate data protection mechanisms.

## 6. Cost and Data Organization Considerations

In addition to security, cost is another important factor to consider when using Amazon S3.

The cost of using Amazon S3 may depend on several factors, including:

- The amount of data stored.
- The number of read and write requests.
- The storage class used.
- Data retrieval charges associated with certain storage classes.
- Data transfer activities.
- The data management features used.

For Cloud Library, the number of book cover images and PDF documents may increase as more books are added to the library. Therefore, appropriate data organization and management strategies should be considered.

### Key Considerations from My Study of Amazon S3

- Use clear and consistent naming conventions for object keys.
- Distinguish between publicly accessible files and files that require authentication.
- Validate file types and file sizes when users upload files.
- Avoid making an entire bucket publicly accessible simply to display certain documents.
- Apply the Principle of Least Privilege when granting access permissions.
- Select appropriate storage classes based on access frequency.
- Monitor storage usage and requests that may generate additional costs.
- Consider using S3 Lifecycle to manage infrequently accessed data or data that is no longer needed.

Through this research, I realized that selecting a storage service should not be based solely on its ability to meet functional requirements. Cost, security, and the long-term operation of the system must also be considered.

## 7. Conclusion

Amazon S3 is an object storage service that can meet various file management requirements in web applications, particularly systems that involve images and documents, such as the Cloud Library Management System.

Through my study of Amazon S3, I gained a better understanding of:

- The differences between object storage and business data storage.
- How Amazon S3 can be combined with Amazon DynamoDB.
- Approaches to organizing and managing files within a system.
- The importance of access control and data security.
- Factors that affect storage costs on AWS.

In addition, I realized that designing a storage solution requires careful consideration of business requirements, access permissions, data security, and operational costs.

In the future, I would like to further explore how Amazon S3 can be integrated into document upload workflows, book cover image delivery, and PDF access management within the library system.

**I hope this article provides useful insights for those who are learning about Amazon S3 and exploring how object storage services can be combined with other components in real-world applications.**

## 8. References

- [Amazon Simple Storage Service (Amazon S3)](https://aws.amazon.com/s3/)

- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)

- [Amazon S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)

## 9. Evidence of Knowledge Sharing with the Community

After researching and summarizing my knowledge of Amazon S3, I shared this article with the AWS Study Group – First Cloud Journey community.

Sharing this article helped me reinforce the knowledge I had acquired, improve my ability to communicate technical concepts, and gain opportunities to exchange knowledge with people studying and working in the field of cloud computing.

### Supporting Images

![overview](/images/3-Blog/Blog1/Blog1.jpg)

![overview](/images/3-Blog/Blog1/Blog2.jpg)

### Published Article

- **Platform:** Facebook.
- **Community:** AWS Study Group – First Cloud Journey.
- **Topic:** Exploring Amazon S3 and Its Application in Storing Documents and Book Images in the Cloud Library Management System.
- **Article Link:** [View the article on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2350500839048208/)
