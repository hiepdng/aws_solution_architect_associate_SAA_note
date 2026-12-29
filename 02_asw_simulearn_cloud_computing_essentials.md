<img width="1138" height="685" alt="image" src="https://github.com/user-attachments/assets/8a4c6b43-9ab0-42c2-ab38-11fbe85e13ec" />  


The web team wants a solution to improve the reliability of their beach wave conditions page.  

Technical Annotations  
Use a bucket policy to secure an S3 bucket.  
Enable static website hosting on the S3 bucket.  
Test access to the webpage hosted on Amazon S3.  

<img width="1021" height="642" alt="image" src="https://github.com/user-attachments/assets/47171e12-522a-4011-9364-5d81026d6a01" />  


<img width="982" height="548" alt="image" src="https://github.com/user-attachments/assets/98900568-76e7-4b26-9a83-b52320f9950f" />

#### questions:
- **With a static website on asw s3, do I need to buy a domain name for my web site**  
  No, you do not need to purchase a domain name. When you enable static website hosting, Amazon S3 provides a website endpoint in the format http://bucket-name.s3-website-Region.amazonaws.com. For small or non-public websites, this endpoint is generally adequate. For a public-facing website, a custom domain name is recommended so that users see friendly URLs. If you use a custom domain, your bucket name must match the domain name, and Amazon Route 53 is required for custom root domains. Please note that the S3 website endpoint does not support HTTPS; Amazon CloudFront can be used for HTTPS.  
  References  
  https://docs.aws.amazon.com/whitepapers/latest/build-static-websites-aws/use-amazon-s3-website-hosting-to-host-without-a-single-web-server.html  
  https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteEndpoints.html  

- **Does aws S3 website endpoint run under EC2 instance?**  
  No, the Amazon S3 website endpoint does not run on an Amazon EC2 instance. Amazon S3 provides HTTP web-serving capabilities directly, so there are no Windows or Linux servers to manage, and no need to provision machines, install operating systems, or configure web servers. Amazon S3 can be used with Amazon EC2 instances to store and retrieve data, but this is a separate use case.  
  References  
  https://docs.aws.amazon.com/whitepapers/latest/build-static-websites-aws/use-amazon-s3-website-hosting-to-host-without-a-single-web-server.html  
  https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AmazonS3.html  

- **Does AWS S3 website endpoint a serverless?**  
  Yes. Amazon S3 static website hosting is serverless from the user's perspective. Amazon S3 serves your content directly, so there are no web servers to provision, manage, or maintain. The solution uses an S3 bucket to host the static website, which removes the need for traditional web server management and can handle unlimited traffic volumes cost-effectively. Please note that Amazon S3 supports static content only and does not support server-side scripting.  
  References  
  https://docs.aws.amazon.com/whitepapers/latest/build-static-websites-aws/use-amazon-s3-website-hosting-to-host-without-a-single-web-server.html  
  https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html   

- **How can I streamline data stored on a static website in AWS S3?**  
  Certainly. To streamline the data stored on your Amazon S3 static website, please consider the following:  

  1. Upload only static assets (HTML, images, JavaScript, CSS) to the bucket.  
  2. Use the AWS CLI 's3 sync' command to recursively upload new or modified files and keep the bucket synchronized with your local folder. This step can be scripted for automated deployment using the AWS API, SDKs, or CLI.  
  3. Use lowercase characters for file and folder names for consistency.  
  4. Add tags to your bucket to analyze spending by project.  
  5. Use a bucket policy to manage access to all content at once, rather than setting permissions on each object individually.  
  6. For large data transfers, consider Amazon S3 Transfer Acceleration.  
  7. Use Amazon CloudFront with Origin Access Control to deliver content securely over HTTPS while keeping Block Public Access enabled.  
  References
  https://docs.aws.amazon.com/whitepapers/latest/build-static-websites-aws/use-amazon-s3-website-hosting-to-host-without-a-single-web-server.html  
  https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-management.html  

- **What scripting languages can I use on a static website on aws S3?**  
  Thank you for your question. On an Amazon S3 static website, you can use client-side scripts, such as JavaScript, which run in the visitor's browser. Amazon S3 does not support server-side scripting languages such as PHP, JSP, or ASP.NET. If you require server-side processing for a dynamic website, AWS offers other resources for hosting dynamic websites.  
  References  
  https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html  

- **Is there a ways to run a script on aws S3 such as delete old data everyday?**  
  Thank you for your question. Amazon S3 does not run scripts itself, but you can delete old data automatically by using an Amazon S3 lifecycle configuration. A lifecycle rule can expire objects after a specified number of days, delete non-current object versions, and remove expired delete markers. Amazon S3 evaluates these rules on a recurring basis, so no custom script is required. To create a rule, please open the Amazon S3 console, select your bucket, and choose Create lifecycle rule on the Management tab. Alternatively, you may create lifecycle rules by using the AWS CLI, API, or SDK. If you require custom logic, you may also run an AWS Lambda function on a schedule to delete objects.  
  References  
  https://docs.aws.amazon.com/wellarchitected/2024-06-27/framework/cost_decomissioning_resources_data_retention.html  
  https://docs.aws.amazon.com/mwaa/latest/userguide/working-dags-delete.html  
  https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html  

- **Give an example of public URL from using aws S3 static website.**  
  Certainly. When you configure an Amazon S3 bucket as a static website, it is available at the Region-specific website endpoint, which follows one of these formats:  

  1. http://bucket-name.s3-website-Region.amazonaws.com  
  2. http://bucket-name.s3-website.Region.amazonaws.com  

  For example, to request the photo.jpg object stored at the root level of a bucket named example-bucket in the US West (Oregon) Region, the URL is:

  http://example-bucket.s3-website.us-west-2.amazonaws.com/photo.jpg  

  Please note that the content must be publicly readable for visitors to access it. In addition, Amazon S3 website endpoints do not support HTTPS. For HTTPS, you may use Amazon CloudFront.  
  References  
  https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteEndpoints.html  












