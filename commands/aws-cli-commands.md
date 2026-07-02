# AWS CLI Commands Used

## Connect to EC2 Instance
ssh -i aws-key.pem ubuntu@<EC2-Public-IP>

## Update Package List
sudo apt update

## Install Unzip
sudo apt install unzip -y

## Download AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

## Extract AWS CLI Package
unzip awscliv2.zip

## Install AWS CLI
sudo ./aws/install

## Verify AWS CLI Installation
aws --version

Example Output:
aws-cli/2.xx.x Python/3.x.x Linux/x86_64

## Configure AWS CLI
aws configure

Example:


AWS Access Key ID [None]: AKIAXXXXXXXXXXXXXXXX
AWS Secret Access Key [None]: ********************************
Default region name [None]: us-east-1
Default output format [None]: json


