**AWS S3 Bucket Setup — Part 3**

**1. Project Overview**

Project: CS651 Project 1 — StudyBoard

Deployment Platform: Amazon Web Services (AWS)

AWS Service: Amazon S3

AWS Region: US East (Ohio), us-east-2

S3 Bucket Name: cs651-studyboard

**Deployed Website:**
http://cs651-studyboard.s3-website.us-east-2.amazonaws.com/

StudyBoard is a web application designed to help students connect classroom whiteboard material with explanations and study resources.
For Part 3, we deployed the website developed in Part 1 to Amazon S3 using static website hosting.

**2. Preparing the Website**

The project contains HTML, CSS, JavaScript and React.
We prepared the production files in Visual Studio Code using the following commands:
npm install
npm run build
The build generated a dist directory containing the website files and supporting assets.

**3. Creating the S3 Bucket**

1. Signed in to the AWS Management Console.
2. Opened Amazon S3 and created a general-purpose bucket.
3. Named the bucket cs651-studyboard.
4. Selected the US East (Ohio) Region.
5. Configured the bucket for static website hosting.

Screenshot 1: AWS S3 bucket overview.
<img width="959" height="563" alt="image" src="https://github.com/user-attachments/assets/8975657e-ed81-4072-b57d-c55e11161d15" />

**4. Configuring Static Website Hosting**

In the bucket's Properties tab, static website hosting was enabled.
The index document was configured as index.html, and bucket permissions were configured to allow public read access to the website files.

Screenshot 2: Static website hosting configuration and endpoint URL.
<img width="959" height="563" alt="image" src="https://github.com/user-attachments/assets/dbed296a-001c-4ace-8161-f90edb4cbbc5" />

**5. Uploading the Website**

The contents of the production dist directory were uploaded to the root of the S3 bucket.
The uploaded content includes:
•	index.html, about.html and contact.html
•	The app and login directories
•	The assets, images, css and js directories

Screenshot 3: S3 bucket Objects tab showing the uploaded website files and folders.
<img width="959" height="563" alt="image" src="https://github.com/user-attachments/assets/d2dfcecd-a494-4e65-af3e-6c55cb66e30d" />

**6. Testing the Deployment**

The website was accessed through its public S3 endpoint.
Website URL: http://cs651-studyboard.s3-website.us-east-2.amazonaws.com/
The Home page was verified to load with its custom styling and navigation.

Screenshot 4: The deployed StudyBoard Home page in a web browser.
<img width="959" height="564" alt="image" src="https://github.com/user-attachments/assets/99113f4c-89e6-4f0e-a400-a4c68ce2176a" />

**7. Issues Encountered and Solutions**

Issue: Missing CSS and JavaScript
During the initial deployment, only the three HTML files were uploaded to the S3 bucket. The website loaded, but its custom styling and navigation were missing.

Solution:
We uploaded the complete contents of the production dist directory, including the CSS, JavaScript, React assets and supporting folders. After refreshing the browser, the custom styling and navigation appeared correctly.

**8. AWS Cost Discussion**

Amazon S3 pricing depends on the amount of data stored, requests and data transfer. Costs can vary by AWS Region and account eligibility for free usage.
Actual AWS cost: USD 0.00
Billing period: October 1 - October 31, 2026
The deployment uses S3 static website hosting rather than a continuously running EC2 instance, eliminating the need for a dedicated web server.

**9. Conclusion**

StudyBoard was deployed to Amazon S3 and made accessible through a public website endpoint. The deployment demonstrates how HTML, CSS, JavaScript and a production-built React frontend can be hosted using AWS S3.


