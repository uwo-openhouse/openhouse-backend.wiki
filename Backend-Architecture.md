The backend system for the Western Open House App is comprised of entirely AWS services:

<img src="https://raw.githubusercontent.com/uwo-openhouse/openhouse-backend/develop/docs/aws-diagram.png" width="900">

* **Lambda Functions** & **API Gateway** are used to provide a REST API for the App & the Admin UI to read & update resources. The API Gateway will validate tokens included with requests from the Admin UI.
* **DynamoDB** is used for data persistence.
* **Cognito User Pools** (along with Client, Domain/Sign In site, and OAuth Resource Server) are used to manage authentication of administrator users with the Admin UI. Admin users can be managed from the Cognito User Pool manager of the AWS Console.
* **CloudFront** & **S3** are used to host the Admin UI. All website files are saved in the S3 bucket, and then is served by CloudFront.

ALL of these resources are configured and managed through the CloudFormation [template.yaml](https://github.com/uwo-openhouse/openhouse-backend/blob/develop/template.yaml) file, and thus any changes should be configured through this template.

The only resources that are not configured through this template are the following:
* **S3 bucket** used to store the lambda functions, which is currently: "uwo-openhouse-backend-builds" (for production) as defined in the [workflow file](https://github.com/uwo-openhouse/openhouse-backend/blob/develop/.github/workflows/deploy_prod.yaml#L10).