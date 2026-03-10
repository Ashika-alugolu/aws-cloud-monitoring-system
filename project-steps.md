# Project Setup and Steps

This document explains how to set up the AWS Cloud Monitoring & Alert System.

## 1. Create an SQS Queue
- Log in to AWS Management Console
- Go to **Amazon SQS** → **Create Queue**
- Name your queue and set parameters
- Test sending/receiving messages

## 2. Create an SNS Topic
- Go to **Amazon SNS** → **Create Topic**
- Add two subscriptions:
  - **Email**: Add your email as endpoint, confirm subscription
  - **SQS**: Attach SQS queue using IAM role, set protocol as AmazonSQS

## 3. Launch an EC2 Instance
- Create EC2 server
- Enable detailed monitoring
- Connect via SSH if needed

## 4. Set Up CloudWatch Alarm
- Go to **CloudWatch** → **Metrics**
- Select EC2 instance → CPU Utilization
- Create **alarm**
  - Trigger → “In alarm”
  - Notification → send to SNS topic
- Save alarm

## 5. Test
- Once CPU threshold is reached, check your email and SQS for notifications