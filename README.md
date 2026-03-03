############
AWS Resource Listing Script
############

This project contains a Bash script that helps to list AWS resources from different services using AWS CLI. The script allows the user to enter the AWS region and the service name as arguments, and it will display the resources available in that region.
This script supports multiple AWS services like EC2, RDS, S3, CloudFront, VPC, IAM, Route53, CloudWatch, CloudFormation, Lambda, SNS, SQS, DynamoDB, and EBS. It checks whether AWS CLI is installed and configured before running the commands.

## Requirements

- Ubuntu/Linux system
- AWS CLI installed
- AWS CLI configured with proper credentials
- Required permissions to access AWS services

# Format for Using this script
./aws_resource_list.sh <aws_region> <aws_service>
