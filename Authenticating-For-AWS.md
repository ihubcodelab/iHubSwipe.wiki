When you want to run the software and send/receive data from the DynamoDB table on AWS, your machine will need to be authenticated with AWS. The AWS Java SDK will check for authentication in a few ways. You can get into the nitty-gritty of how it works [here.](https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/setup-credentials.html)

We found that the quickest way is to set the environment variables on the Windows machines running the software, and failing that, set the credentials file that AWS creates.

To get the credentials yourself, you can check the CodeLab staff guide for a set of credentials, or create new ones through the AWS IAM management console.