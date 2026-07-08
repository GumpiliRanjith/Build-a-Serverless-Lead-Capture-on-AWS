Full Architecture
<img src="images/arch.png" alt="Featured Project architecture" width="100%">
Step 1: Create an S3 Bucket

<img src="images/s3_bucket.png">

* Open the AWS Management Console.
* Navigate to Amazon S3.
* Create a new bucket with a globally unique name.
* Keep Block Public Access enabled (recommended).
* Upload the static website files (HTML, CSS, JavaScript).
* Note the bucket name for later configuration.

⸻

Step 2: Configure the S3 Bucket Policy
<img src="images/s3_content.png">


* Open the bucket’s Permissions tab.
* Add a bucket policy to allow the required access.
* Apply the least-privilege principle.
* Save the policy.
* Verify that the policy is correctly attached.

⸻

Step 3: Configure Static Website Hosting (Optional)

<img src="images/s3_hosting.png">

* Enable Static Website Hosting.
* Specify the index document (e.g., index.html).
* Save the configuration.
* Test that the website loads successfully.

⸻

Step 4: Create the API Gateway

<img src="images/api.png">

* Open Amazon API Gateway.
* Create a new HTTP API or REST API.
* Create a resource (e.g., /contact).
* Add a POST method.
* Connect the API to the Lambda function.
* Deploy the API.
* Copy the API endpoint URL.

⸻

Step 5: Create the Lambda Function

<img src="images/s3_bucket.png">

* Navigate to AWS Lambda.
* Create a new function from scratch.
* Select the appropriate runtime (e.g., Node.js or Python).
* Assign an IAM execution role.
* Add the function code to process incoming requests.
* Deploy the function successfully.

⸻

Step 6: Configure the IAM Role

<img src="images/s3_bucket.png">

* Create an IAM role for Lambda.
* Attach permissions to:
    * Access Amazon DynamoDB.
    * Send emails using Amazon SES.
    * Write logs to Amazon CloudWatch.
* Attach the role to the Lambda function.

⸻

Step 7: Create the DynamoDB Table

<img src="images/dynamodbrables.png">

* Open Amazon DynamoDB.
* Create a new table.
* Define the partition key (e.g., email or requestId).
* Use on-demand capacity mode.
* Save the table.
* Verify that the table is active.

⸻

Step 8: Verify Amazon SES Email Identity

<img src="images/amazonSES.png">

* Open Amazon SES.
* Verify the sender email address.
* Wait until the verification status is Verified.
* Ensure the Lambda function uses the verified email address.

⸻

Step 9: Connect SES with Lambda

<img src="images/s3_bucket.png">

* Update the Lambda function to send emails using Amazon SES.
* Configure the sender and recipient email addresses.
* Handle email delivery errors.
* Deploy the updated code.

⸻

Step 10: Connect the Frontend with API Gateway

<img src="images/s3_bucket.png">

* Update the frontend JavaScript.
* Replace the placeholder API URL with the deployed API Gateway endpoint.
* Send form data using a POST request.
* Handle success and error responses.

⸻

Step 11: Test the Application

<img src="images/s3_bucket.png">

* Open the hosted website.
* Fill in the contact form.
* Submit the form.
* Verify that the API request is successful.

⸻

Step 12: Verify Data in DynamoDB

<img src="images/dynamodb.png">

* Open the DynamoDB table.
* Navigate to Explore table items.
* Confirm that the submitted form data has been stored successfully.

⸻

Step 13: Verify Email Delivery

<img src="images/email.png">

* Check the recipient’s inbox.
* Confirm that the email was received.
* Verify that the email content matches the submitted form data.

⸻

Step 14: Monitor CloudWatch Logs

<img src="images/cloudwatch.png">

* Open Amazon CloudWatch.
* Navigate to the Lambda log group.
* Verify successful Lambda execution.
* Check for any errors or warnings.

⸻

Step 15: Project Outcome

<img src="images/arch.png">

* Successfully hosted a static website using Amazon S3.
* Exposed backend functionality using Amazon API Gateway.
* Processed requests with AWS Lambda.
* Stored user submissions in Amazon DynamoDB.
* Sent email notifications using Amazon SES.
* Monitored application activity with Amazon CloudWatch.
* Managed secure access using IAM roles and bucket policies.

⸻

Skills Demonstrated

* Amazon S3
* S3 Bucket Policies
* Static Website Hosting
* Amazon API Gateway
* AWS Lambda
* Amazon DynamoDB
* Amazon SES
* Amazon CloudWatch
* IAM Roles and Policies
* Serverless Architecture
* REST APIs
* Event-Driven Processing

This project is portfolio-ready and showcases practical AWS skills that are commonly used in production serverless applications. It will make a strong addition to your GitHub and LinkedIn profile.