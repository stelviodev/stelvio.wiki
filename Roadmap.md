### v 0.11.0

- [x] DocumentDB
- [ ] VPC 
  - [ ] update existing components so they can be put to vpc
  - [ ] bastion and tunnel so we can connect to vpc from local
- [ ] Step Functions
- [ ] Durable Functions
- [ ] component instances shared between envs

### v 0.12.0

- [ ] Aurora - serverless postgres/mysql
- [ ] RDS

### v 0.13

- [ ] Framework Specific Components (DjangoApp, FastAPIApp, FlaskApp, FastMCPApp, ...)
- [ ] Local cloud-enabled apps / hooks 

### v 0.14.0

- [ ] ECS
- [ ] Secrets Manager / Parameter Store
- [ ] Redis
- [ ] OpenSearch

### v 0.15.0

- [ ] Improvements for `StaticWebsite`


### Ideas

- [ ] TUI (resource tree, resource detail, live log streaming, recent log history)
- [ ] Bedrock/Batch
- [ ] Planetscale, Turso
- [ ] Hooks/Signals 

## Previous versions

### v 0.10.1

- [x] several bug fixes, and refactorings
- [x] vpc in functions

### v 0.10.0
- [x] API Gateway v2 - HTTP API
- [x] API Gateway - Websocket API
- [x] Customization
- [x] VPC component 
- [x] misc improvements

### v 0.9.0

- [x] Cognito
- [x] `stelvio` command added in addition to `stlv`
- [x] CLI improvements
- [x] CLI inits git repo

### v 0.8.0

- [x] Integration tests (in addition to existing unit tests)
- [x] Stelvio components to Pulumi's ComponentResource
- [x] Tagging
- [x] AppSync


### v 0.7.0

- [x] Cron (using EventBridge)
- [x] SES
- [x] SQS
- [x] SNS
- [x] Bucket notifications
- [x] Queue filters
- [x] Make function linkable
- [x] Improvements to dev mode (size limit, streaming)
- [x] Improvements for `Router`
- [x] Allow to directly change Pulumi properties that Stelvio doesn’t support

### v 0.6.0 

- [x] Lambda - function url
- [x] Router (Cloudfront)
- [x] State file upload to S3
- [x] Live lambda POC

### v 0.5.0 

- [x] S3 based Static website component
- [x] API gateway - settings for regional/edge and stage name
- [x] Dynamo DB streams
- [x] API gateway - authorizers
- [x] API gateway - CORS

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