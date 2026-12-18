# Scalable-Web-Architecture-Monitoring-AWS
AWS project demonstrating S3 static website hosting, EC2, IAM security and CloudWatch monitoring
# Scalable Web Architecture & Monitoring using AWS

## Project Overview

This project demonstrates static website hosting, secure resource management, EC2 instance administration, and infrastructure monitoring using Amazon Web Services (AWS).

## Technologies Used

- Amazon S3
- Amazon EC2
- AWS IAM
- Amazon CloudWatch
- Amazon SNS
- AWS Billing and Cost Management

## Project Implementation

### 1. Static Website Hosting – Amazon S3
- Created an S3 bucket.
- Uploaded HTML website files.
- Configured static website hosting.
- Configured bucket policies for public website access.

### 2. Identity and Access Management – IAM
- Created an EC2 IAM role.
- Configured permissions following the principle of least privilege.
- Attached the IAM role to the EC2 instance.

### 3. Virtual Server – Amazon EC2
- Launched an EC2 instance.
- Configured instance access.
- Attached the appropriate IAM role.

### 4. Monitoring – Amazon CloudWatch
- Monitored EC2 CPU utilization.
- Created a CloudWatch alarm.
- Configured a CPU utilization threshold of 70%.
- Configured notifications where applicable.

### 5. Cost Management
- Created an AWS budget.
- Configured spending notifications.
- Monitored AWS resource usage.

## Architecture

```text
             Users
               |
               v
          Amazon S3
        Static Website
               
          Amazon EC2
               |
             IAM Role
               |
          CloudWatch
               |
          CPU Metrics
               |
         CloudWatch Alarm
               |
             SNS
               |
        Email Notification
```

## Screenshots

Project implementation screenshots are available in the `screenshots` folder.

## Learning Outcomes

- Learned AWS static website hosting.
- Understood IAM roles and policies.
- Practiced EC2 instance management.
- Implemented CloudWatch monitoring and alarms.
- Learned AWS billing and cost management.

## Author

Mona Chowdary
