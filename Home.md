Welcome to the dotnet6-Multiple-Aws-Lambda-Functions wiki!

If you use the AWS Lambda Project(.Net Core) template, you can only write one function per project. You can see that the aws-lambda-tools-defaults.json file only contains configuration for one function.

However, if you use AWS Serverless Application(.Net Core) template, you can manage multiple Lambda functions in one project to response to different API call using API Gateway. This is achieved through CloudFormation.

### Create AWS Serverles Application .NET Core
![image](https://user-images.githubusercontent.com/13991856/180315213-30e0392b-aa7c-442d-a169-3ba6555518c7.png)

## Create Project and Select Empty Serverless Application
![image](https://user-images.githubusercontent.com/13991856/180315709-ccc98f97-0c33-4b7a-b339-8ed50181fe0f.png)

Remove APIGatewayProxyResponse function

To use multiple functions in single project we need serverless.template and reference from ‘aws-lambda-tools-defaults.json’ file.

![image](https://user-images.githubusercontent.com/13991856/180316970-b4003a90-57a1-491e-b0a5-341f8065ea6a.png)

## Replace Resources 
In template file we need to set references to all function handler with different name under Recources.

![image](https://user-images.githubusercontent.com/13991856/180318180-2a2ec916-09cd-4d14-894b-29f820ffca44.png)


## Test using Mock Tool
![image](https://user-images.githubusercontent.com/13991856/180318312-b91b32dc-f77f-4cbc-a2d1-22f7718fc977.png)



