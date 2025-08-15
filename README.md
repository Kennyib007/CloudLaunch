# Semester 3 – Month 1 Assessment
CloudLaunch, a basic company website that stores internal private documents deployed using AWS core services. This exercise demonstrates my understanding of AWS fundamentals such as S3 static website hosting, IAM access control, and basic VPC design.


## **Task 1 – Static Website Hosting Using S3 + IAM User with Limited Permissions**

### S3 Buckets Created
To create the required S3 buckets for this exercise, navigate to s3 from the management console and click create buckets.

**Bucket 1- cloudlaunch-site-bucket-kennyib**
Bucket name: cloudlaunch-site-bucket-kennyib. As part of the configuration to meet assignment requirment for public access and static website
 - Uncheck “Block all public access” to allow public read.
 - Enable Static website hosting in the bucket properties.
 - Upload static website file HTML/CSS/JS files.
 - Configure Bucket policy to allow GetObject for everyone using this policy  [Link](<./bucket_policy.json>)

**Bucket 2- cloudlaunch-private-bucket**  
   - No public access.
   - Only `cloudlaunch-user-kennyib` can upload (`PutObject`) and download (`GetObject`) objects.
   - No delete permissions.

**Bucket 3- cloudlaunch-visible-only-bucket**  
   - No public access.
   - `cloudlaunch-user` can only list the bucket name, not access files.

**Bonus- CloudFront Integration** 
Using the management console, search and navigate to CloudFront and create distribution, follow the required prompts and include the cloudlaunch-site-bucket-kennyib endpoint as the origin, utilize recommended caching and viewer protocol policy to redirect HTTP to HTTPS and copy the domain url to confirm availability.
  - [**View Website**](<http://cloudlaunch-site-bucket-kennyib.s3-website-us-east-1.amazonaws.com>)  
  - CloudFront distribution for HTTPS: [**CloudFront Link**](<d3tazhsh21kvjp.cloudfront.net>)

### IAM User – `cloudlaunch-user-kennyib`
Navigate to IAM via the management console and create user, grant management console access, geenrate initial password and check the box to force  password change during login. progress to the next page and direct policy attachment to user afterwhich you can proceed to generate a custom policy with the following permissions.

  -  Access limited to only the above three buckets.
  - `ListBucket` on all three buckets.
  - `GetObject` + `PutObject` on `cloudlaunch-private-bucket` only.
  - `GetObject` on `cloudlaunch-site-bucket` only.
  - No access to the contents of `cloudlaunch-visible-only-bucket`.
  - No DeleteObject permissions anywhere.

- **IAM Policy JSON:** See [`cloudlaunch-user-kennyib-policy.json`](./cloudlaunch-user-kennyib-policy.json)


## ** VPC Design for CloudLaunch Environment**
Navigate to the VPC console and and create VPC for this use case we will be creating the resources seperately and attaching them to each other, so select only VPC.

### VPC Details
Create a VPC with **Name:** `cloudlaunch-vpc` and **CIDR:** `10.0.0.0/16`. Proceed to the subnet console and create the following subnets within the `cloudlaunch-vpc` **cloudlaunch-public-subnet** – `10.0.1.0/24` **cloudlaunch-app-subnet** – `10.0.2.0/24` (Private) and **cloudlaunch-db-subnet** – `10.0.3.0/28`(Private).

### Internet Gateway
Create the internet gateway **Name:** `cloudlaunch-igw` and attach it to `cloudlaunch-vpc`.

### Route Tables
For the route tables create **Public RT (`cloudlaunch-public-rt`)**  and associate it with the `cloudlaunch-public-subnet`. Also edit the routes to include `0.0.0.0/0` → `cloudlaunch-igw` to send all internet-bound traffic to cloudlaunch-igw.

Create **Private RT – App (`cloudlaunch-app-rt`)** and associate it with `cloudlaunch-app-subnet`. Ensure no additional route to igw or NAT gateways are included. Create **Private RT2 – DB (`cloudlaunch-db-rt`)** and associate it with `cloudlaunch-db-subnet`. Also with no internet route.

### Security Groups
Navigate to security groups and configure **cloudlaunch-app-sg** allowing port `80` HTTP within VPC CIDR `10.0.0.0/16` also configure **cloudlaunch-db-sg** Allowing Port `3306` MySQL from App Subnet CIDR `10.0.2.0/24`.

### IAM Permission – `cloudlaunch-user-kennyib`
Navigate to IAM via the management console and edit the custom policy attached to user `cloudlaunch-user-kennyib` to include read-only (list/view) access to the VPC alone and its components (subnets, route table, security groups)


## **Credentials for Testing**
- **Console URL:** `<https://kenny-training-general.signin.aws.amazon.com/console>`
- **Username:** `cloudlaunch-user-kennyib`
- **Password:** `Ojh9B42(`

*Password change required on first login.*
