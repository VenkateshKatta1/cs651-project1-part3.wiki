# AWS S3 Bucket Setup — Part 3

## 1. Project Overview

**Project:** CS651 Project 1 — StudyBoard  
**Deployment Platform:** Amazon Web Services (AWS)  
**AWS Service:** Amazon S3  
**AWS Region:** US East (Ohio), `us-east-2`  
**S3 Bucket Name:** `cs651-studyboard`

**Deployed Website:**  
http://cs651-studyboard.s3-website.us-east-2.amazonaws.com/

StudyBoard is a web application designed to help students connect classroom whiteboard material with explanations and study resources.

For Part 3, we deployed the website developed in Part 1 to Amazon S3 using static website hosting.

---

## 2. Preparing the Website

The project contains:

- HTML
- CSS
- JavaScript
- React

We prepared the production files in Visual Studio Code using the following commands:

```bash
npm install
npm run build
```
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
- index.html
- about.html
- contact.html
- app/
- login/
- assets/
- images/
- css/
- js/

These files contain the HTML pages, React application files, stylesheets, JavaScript files, images, and supporting assets required for the StudyBoard website.

Screenshot 3: S3 bucket Objects tab showing the uploaded website files and folders.
<img width="959" height="563" alt="image" src="https://github.com/user-attachments/assets/d2dfcecd-a494-4e65-af3e-6c55cb66e30d" />

**6. Testing the Deployment**

After uploading the complete production build, the website was accessed through its public Amazon S3 website endpoint.

Website URL: http://cs651-studyboard.s3-website.us-east-2.amazonaws.com/

The following pages were tested:
- Home
- About
- Contact
- App
- Sign In

The Home page was verified to load correctly with:
- Custom CSS styling
- Navigation menu
- Images
- Buttons
- JavaScript functionality
- React-based application pages

Screenshot 4: The deployed StudyBoard Home page in a web browser.
<img width="959" height="564" alt="image" src="https://github.com/user-attachments/assets/99113f4c-89e6-4f0e-a400-a4c68ce2176a" />

**7. Issues Encountered and Solutions**

Issue — Missing CSS and JavaScript

During the initial deployment, only the three HTML files were uploaded to the S3 bucket.

The website opened successfully, but the following elements were missing:
- Custom styling
- Navigation
- JavaScript functionality
- React assets
- Supporting files

**Solution**
The complete contents of the production dist directory were uploaded to the S3 bucket.

This included:
- CSS files
- JavaScript files
- React assets
- Images
- App files
- Login files
- Supporting folders

After uploading all required files and refreshing the browser, the website displayed correctly with its styling, navigation, images, and functionality.

**8. AWS Cost Discussion**

Amazon S3 pricing depends mainly on:
- Storage usage
- Number of requests
- Data transfer
- AWS Region
- Account eligibility for free usage

For this project, the current AWS billing information shows:
Actual AWS Cost: USD 0.00
Billing Period: October 1 – October 31, 2026

The StudyBoard website is a relatively small static website and generates only a small amount of storage usage, requests, and data transfer.

At the time the AWS bill was checked, both the overall estimated AWS bill and the Amazon S3 service charges were USD 0.00.

The deployment uses Amazon S3 static website hosting rather than a continuously running EC2 web server. Therefore, there is no need to keep a dedicated virtual server running continuously.

The AWS bill is still considered an estimated bill for the current billing period, so the final amount may change slightly if additional usage occurs.

**9. Deployment Summary**

<html>
<body>
<!--StartFragment--><html><head></head><body>
Item | Configuration
-- | --
Project | CS651 Project 1 — StudyBoard
AWS Service | Amazon S3
Region | US East (Ohio)
Region Code | us-east-2
Bucket Name | cs651-studyboard
Hosting Type | Static Website Hosting
Index Document | index.html
Current AWS Cost | USD 0.00
Website Status | Live
Website URL | http://cs651-studyboard.s3-website.us-east-2.amazonaws.com/


</body></html><!--EndFragment-->
</body>
</html>

**10. Conclusion**

StudyBoard was successfully deployed to Amazon S3 and made accessible through a public static website endpoint.
The deployment demonstrates how a frontend application containing HTML, CSS, JavaScript, images, and a production-built React application can be hosted using Amazon S3.
The final website is publicly accessible and includes the latest StudyBoard frontend updates and images.
Live Website:
http://cs651-studyboard.s3-website.us-east-2.amazonaws.com/
```