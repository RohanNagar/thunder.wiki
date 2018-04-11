Currently, deploying Thunder requires an AWS account. You will need to create a DynamoDB Table and set up SES (Simple Email Service) for an email address that you will send verification emails from. After that is set up, you can create a Kubernetes cluster on any cloud provider and deploy Thunder to that cluster.

In the coming releases, Thunder will include more options for database providers, which will lessen the AWS requirement.

To create a DynamoDB table, use the template in `scripts/aws/dynamo-table.yaml` and deploy that template to AWS using CloudFormation. Use the desired table name as the `TableName` parameter to the template.

Set up SES using the instructions in the AWS console.

Create a cluster using Google Kubernetes Engine (GKE), AWS Elastic Container Service (EKS), or Azure Container Service (AKS). Connect to this cluster with `kubectl`.

For now, follow the steps given in the README for Kubernetes deployments of Thunder.

[Click here](https://github.com/RohanNagar/thunder#running-on-kubernetes)