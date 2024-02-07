
***
Welcome to the AWS-SAA03 wiki!

IAM > Security Credentials.

Access keys
Use access keys to send programmatic calls to AWS from the AWS CLI, AWS Tools for PowerShell, AWS SDKs, or direct AWS API calls.  _**You can have a maximum of two access keys**_ (active or inactive) at a time. Learn more 

***


AWS CLI

Based on your Operating System you need to instal AWS CLI. Accept default installation prompt.
To Check if the CLI is installed correctly enter_**##  aws --version**_ so it will show you aws version.

***

To Configure CLI profile aws console 
aws configure --profile iamadmin-production /**<<name of the profile>>
1. AWS Access Key ID:
2. AWS Secret Access Key:
3. Default Region name : <<ex. us-east-1>>

To check if the aws profile is configure or not enter below command

## # **aws s3 ls --> This will give you list of s3 bucket.**
## # **aws s3 ls --profile iamadmin-production /[Name of profile you create above] ** 









