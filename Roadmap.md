

### v 0.4.0

- [ ] Custom domains from AWS and Cloudflare
- [ ] Dynamo DB indexes support

### v 0.5.0 

- [ ] S3 Buckets
- [ ] State file upload to s3

### v 0.6.0

- [ ] API gateway - settings regional/edge/private
- [ ] API gateway - authorizers
- [ ] API gateway - CORS
- [ ] Lambda - function url
- [ ] Allow to directly change Pulumi properties that Stelvio doesn’t support

### v 0.7.0 

- [ ] SQS

### v 0.8.0 

- [ ] SNS

### v 0.9.0 

- [ ] Cron (CloudWatch Events/EventBridge)

### v 0.10.0

- [ ] Aurora - serverless postgres/mysql

From here it's quite open and might change according to feedback.

### v later

- [ ] Cognito
- [ ] AppSync
- [ ] Step functions
- [ ] Live lambda
- [ ] VPC
- [ ] RDS
- [ ] DocumentDB
- [ ] ECS


## Previous versions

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