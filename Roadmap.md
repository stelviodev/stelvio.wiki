### v 0.5.0 

- [x] S3 based Static website component
- [x] API gateway - settings for regional/edge and stage name
- [x] Dynamo DB streams
- [ ] API gateway - authorizers
- [ ] API gateway - CORS
- [ ] Lambda - function url
- [ ] State file upload to S3

### v 0.6.0 

- [ ] Bedrock
- [ ] Allow to directly change Pulumi properties that Stelvio doesn’t support
- [ ] Integration tests (in addition to existing unit tests)
- [ ] Live lambda POC
- [ ] Console POC --> 


### v 0.7.0

- [ ] Cron (using EventBridge)

## PROD readiness


### v 0.8.0 

- [ ] SQS
- [ ] Aurora - serverless postgres/mysql

### v 0.9.0 

- [ ] SNS
- [ ] SES

From here it's quite open and might change according to feedback.

### v later

- [ ] Cognito
- [ ] AppSync
- [ ] Step functions
- [ ] Live lambda (ready)
- [ ] VPC
- [ ] RDS
- [ ] DocumentDB
- [ ] ECS


## Previous versions

### v 0.4.0

- [x] Custom domains from AWS and Cloudflare
- [x] Dynamo DB indexes support
- [x] S3 Buckets

### v 0.3.0 

- [x] Stelvio's own **CLI**
- [x] Support for environments
- [x] Automatic installation of Pulumi (non global, specific version)

### v 0.2.0

- [x] Tests 
- [x] Add `resources` properties to components so users can get Pulumi resource that Stelvio created
  - [x] Function
  - [x] Dynamo
  - [x] API Gateway
- [x] Lambda dependency management
- [x] Lambda layers

### v 0.1.0

- [x] Single file lambdas
- [x] Folder based lambdas
- [x] DynamoDB basic table
- [x] Linking system
- [x] API gateway