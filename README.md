# AWS Cloud Monitoring and Alert System

This project implements a cloud monitoring solution using AWS services.

## Services Used
- EC2
- CloudWatch
- SNS
- SQS

## Features
- Monitor EC2 CPU utilization
- Trigger alarms using CloudWatch
- Send alerts through SNS
- Queue notifications using SQS

## Architecture
EC2 → CloudWatch Alarm → SNS Topic → Email & SQS Queue

## Architecture

![Architecture](architecture.png)