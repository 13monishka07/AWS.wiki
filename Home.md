Welcome to the AWS wiki!
## What is AWS Account?
An AWS (Amazon Web Services) account is a virtual container that holds your AWS resources and serves as a gateway to access and manage those resources. It's the fundamental unit of accessing and billing within AWS. You use an AWS account to create and manage your cloud resources like virtual servers, storage, and databases. 

**``AWS account ---> Virtual Container ---> holds AWS resources ---> serve as gateway ---> to access and manage ---> resources.``**

**`Fundamental unit ---> of accessing and billing ---> within AWS.`**

**`you can use ---> AWS account ---> create and manage ---> cloud resources.`**

An AWS account is also the basic security boundary for your AWS resources. Resources that you create in your account are available for those users who have credentials for your account. 

**`AWS account ---> security boundary.`**


### AWS accounts work seamlessly with the following services:

## IAM: 
Your AWS account is closely integrated with AWS Identity and Access Management (IAM). You can use IAM with your account to ensure that other people who work in your account have as much access as they need to get their jobs done. You also use IAM to control access to all of your AWS resources, not only account specific information. 

**`AWS account ---> integrated with ---> IAM.`**

**`Use IAM ---> with your AWS account ---> to ensure ---> other people ---> who work in your account ---> have much access as they needed ---> to get their jobs done.`**

**`Use IAM ---> control access ---> all resources.`**


## AWS Organization/ AWS Control Tower:
An organization is a collection of AWS accounts that you can manage centrally and organize into a hierarchical, tree-like structure.
it helps you to centrally manage billing, control access of AWS resources to multiple accounts.

**`Organization ---> collection ---> AWS accounts ---> manage centrally.`**

AWS Organizations and Control Tower both help to manage multiple AWS accounts, but they offer different levels of automation and governance. AWS Organizations provides a base for account management and policy control, while Control Tower builds upon this with automated setup, governance, and a predefined landing zone. 