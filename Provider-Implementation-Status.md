# Providers

Lumi can be used to manage and automate a wide variety of hosted and on-premise infrastructure providers.  These providers are supported in Lumi via a Lumipack which describes the set of Resources that can be managed by that provider.

These provider packages can be authored independently of the core Lumi project and hosted in the Lumi package manager. However, we will manage the development of the most heavily used providers as part of the Lumi project.  We fully expect open source contributions to these providers to be a key part of their development and evolution.

Our current point-in-time view of the providers we expect to prioritize is listed below. Note that we may continue to adjust priorities as new users and scenarios 

| Provider     | Target Milestone Start | Priority | Size | Progress |
|--------------|------------------------|----------|------|----------|
| AWS          | 0.1                    | 1        | XL   | 14/200   |
| Google Cloud | 0.5                    | 1        | L    |          |
| Kubernetes   | 0.5                    | 1        | M    |          |
| Azure        |                        | 1        | L    |          |
| DigitalOcean |                        | 3        | M    |          |
| GitHub       | 0.3                    | 4        | M    |          |
| OpenStack    |                        | 4        | L    |          |
| Heroku       |                        | 4        | M    |          |
| vSphere      |                        | 4        | S    |          |

## AWS

The AWS provider is both the largest and also expected to be the most heavily used provider in the near term.  For our early milestones, we are focusing on coverage of key resources to enable key customer/demo scenarios.  We expect prioritization to evolve dynamically based on feedback, but the below list captures a point-in-time view of our status.

| Category               | Resource                      | Done | Target | Pri |
|------------------------|-------------------------------|------|--------|-----|
| EC2                    | Instance                      | Yes  | 0.1    | 1   |
| EC2                    | SecurityGroup                 | Yes  | 0.1    | 1   |
| IAM                    | Role                          | Yes  | 0.1    | 1   |
| S3                     | Bucket                        | Yes  | 0.1    | 1   |
| S3                     | Object                        | Yes  | 0.1    | 1   |
| ApiGateway             | Deployment                    | Yes  | 0.2    | 1   |
| ApiGateway             | RestApi                       | Yes  | 0.2    | 1   |
| ApiGateway             | Stage                         | Yes  | 0.2    | 1   |
| DynamoDB               | Table                         | Yes  | 0.2    | 1   |
| ElasticBeanstalk       | Application                   | Yes  | 0.2    | 1   |
| ElasticBeanstalk       | ApplicationVersion            | Yes  | 0.2    | 1   |
| ElasticBeanstalk       | Environment                   | Yes  | 0.2    | 1   |
| Lambda                 | Function                      | Yes  | 0.2    | 1   |
| Lambda                 | Permission                    | No   | 0.3    | 1   |
| ApplicationAutoScaling | ScalableTarget                | No   | 0.5    | 2   |
| ApplicationAutoScaling | ScalingPolicy                 | No   | 0.5    | 2   |
| AutoScaling            | AutoScalingGroup              | No   | 0.5    | 2   |
| AutoScaling            | LaunchConfiguration           | No   | 0.5    | 2   |
| EC2                    | InternetGateway               | No   | 0.5    | 2   |
| EC2                    | Route                         | No   | 0.5    | 2   |
| EC2                    | RouteTable                    | No   | 0.5    | 2   |
| EC2                    | SecurityGroupEgress           | No   | 0.5    | 2   |
| EC2                    | SecurityGroupIngress          | No   | 0.5    | 2   |
| EC2                    | Subnet                        | No   | 0.5    | 2   |
| EC2                    | SubnetRouteTableAssociation   | No   | 0.5    | 2   |
| EC2                    | VPC                           | No   | 0.5    | 2   |
| EC2                    | VPCGatewayAttachment          | No   | 0.5    | 2   |
| ECS                    | Cluster                       | No   | 0.5    | 2   |
| ECS                    | Service                       | No   | 0.5    | 2   |
| ECS                    | TaskDefinition                | No   | 0.5    | 2   |
| ElasticLoadBalancingV2 | Listener                      | No   | 0.5    | 2   |
| ElasticLoadBalancingV2 | ListenerRule                  | No   | 0.5    | 2   |
| ElasticLoadBalancingV2 | LoadBalancer                  | No   | 0.5    | 2   |
| ElasticLoadBalancingV2 | TargetGroup                   | No   | 0.5    | 2   |
| IAM                    | InstanceProfile               | Yes  | 0.5    | 2   |
| Logs                   | LogGroup                      | No   | 0.5    | 2   |
| CloudWatch             | Alarm                         | No   |        | 2   |
| ECR                    | Repository                    | No   |        | 2   |
| ElasticLoadBalancing   | LoadBalancer                  | No   |        | 2   |
| KMS                    | Alias                         | No   |        | 2   |
| KMS                    | Key                           | No   |        | 2   |
| Logs                   | LogStream                     | No   |        | 2   |
| Logs                   | MetricFilter                  | No   |        | 2   |
| Logs                   | SubscriptionFilter            | No   |        | 2   |
| SNS                    | Subscription                  | No   |        | 2   |
| SNS                    | Topic                         | No   |        | 2   |
| SNS                    | TopicPolicy                   | No   |        | 2   |
| SQS                    | Queue                         | No   |        | 2   |
| SQS                    | QueuePolicy                   | No   |        | 2   |
| EFS                    | FileSystem                    | No   | 0.5    | 3   |
| EFS                    | MountTarget                   | No   | 0.5    | 3   |
| AutoScaling            | LifecycleHook                 | No   |        | 3   |
| AutoScaling            | ScalingPolicy                 | No   |        | 3   |
| AutoScaling            | ScheduledAction               | No   |        | 3   |
| CertificateManager     | Certificate                   | No   |        | 3   |
| Cognito                | IdentityPool                  | No   |        | 3   |
| Cognito                | IdentityPoolRoleAttachment    | No   |        | 3   |
| Cognito                | UserPool                      | No   |        | 3   |
| Cognito                | UserPoolClient                | No   |        | 3   |
| Cognito                | UserPoolGroup                 | No   |        | 3   |
| Cognito                | UserPoolUser                  | No   |        | 3   |
| Cognito                | UserPoolUserToGroupAttachment | No   |        | 3   |
| Config                 | ConfigRule                    | No   |        | 3   |
| Config                 | ConfigurationRecorder         | No   |        | 3   |
| Config                 | DeliveryChannel               | No   |        | 3   |
| EC2                    | CustomerGateway               | No   |        | 3   |
| EC2                    | DHCPOptions                   | No   |        | 3   |
| EC2                    | EIP                           | No   |        | 3   |
| EC2                    | EIPAssociation                | No   |        | 3   |
| EC2                    | FlowLog                       | No   |        | 3   |
| EC2                    | Host                          | No   |        | 3   |
| EC2                    | NatGateway                    | No   |        | 3   |
| EC2                    | NetworkAcl                    | No   |        | 3   |
| EC2                    | NetworkAclEntry               | No   |        | 3   |
| EC2                    | NetworkInterface              | No   |        | 3   |
| EC2                    | NetworkInterfaceAttachment    | No   |        | 3   |
| EC2                    | PlacementGroup                | No   |        | 3   |
| EC2                    | SpotFleet                     | No   |        | 3   |
| EC2                    | SubnetCidrBlock               | No   |        | 3   |
| EC2                    | SubnetNetworkAclAssociation   | No   |        | 3   |
| EC2                    | Volume                        | No   |        | 3   |
| EC2                    | VolumeAttachment              | No   |        | 3   |
| EC2                    | VPCCidrBlock                  | No   |        | 3   |
| EC2                    | VPCDHCPOptionsAssociation     | No   |        | 3   |
| EC2                    | VPCEndpoint                   | No   |        | 3   |
| EC2                    | VPCPeeringConnection          | No   |        | 3   |
| EC2                    | VPNConnection                 | No   |        | 3   |
| EC2                    | VPNConnectionRoute            | No   |        | 3   |
| EC2                    | VPNGateway                    | No   |        | 3   |
| EC2                    | VPNGatewayRoutePropagation    | No   |        | 3   |
| ElastiCache            | CacheCluster                  | No   |        | 3   |
| ElastiCache            | ParameterGroup                | No   |        | 3   |
| ElastiCache            | ReplicationGroup              | No   |        | 3   |
| ElastiCache            | SecurityGroup                 | No   |        | 3   |
| ElastiCache            | SecurityGroupIngress          | No   |        | 3   |
| ElastiCache            | SubnetGroup                   | No   |        | 3   |
| ElasticBeanstalk       | ConfigurationTemplate         | No   |        | 3   |
| IAM                    | AccessKey                     | No   |        | 3   |
| IAM                    | Group                         | No   |        | 3   |
| IAM                    | ManagedPolicy                 | No   |        | 3   |
| IAM                    | Policy                        | No   |        | 3   |
| IAM                    | User                          | No   |        | 3   |
| IAM                    | UserToGroupAddition           | No   |        | 3   |
| Kinesis                | Stream                        | No   |        | 3   |
| KinesisFirehose        | DeliveryStream                | No   |        | 3   |
| Lambda                 | EventSourceMapping            | No   |        | 3   |
| Lambda                 | Alias                         | No   |        | 3   |
| Lambda                 | Version                       | No   |        | 3   |
| Logs                   | Destination                   | No   |        | 3   |
| S3                     | BucketPolicy                  | No   |        | 3   |
| ApiGateway             | Account                       | No   |        | 4   |
| ApiGateway             | ApiKey                        | No   |        | 4   |
| ApiGateway             | Authorizer                    | No   |        | 4   |
| ApiGateway             | BasePathMapping               | No   |        | 4   |
| ApiGateway             | ClientCertificate             | No   |        | 4   |
| ApiGateway             | Method                        | No   |        | 4   |
| ApiGateway             | Model                         | No   |        | 4   |
| ApiGateway             | Resource                      | No   |        | 4   |
| ApiGateway             | UsagePlan                     | No   |        | 4   |
| ApiGateway             | UsagePlanKey                  | No   |        | 4   |
| CloudFormation         | Authentication                | No   |        | 4   |
| CloudFormation         | CustomResource                | No   |        | 4   |
| CloudFormation         | Init                          | No   |        | 4   |
| CloudFormation         | Interface                     | No   |        | 4   |
| CloudFormation         | Stack                         | No   |        | 4   |
| CloudFormation         | WaitCondition                 | No   |        | 4   |
| CloudFormation         | WaitConditionHandle           | No   |        | 4   |
| CloudFront             | Distribution                  | No   |        | 4   |
| CloudTrail             | Trail                         | No   |        | 4   |
| CodeBuild              | Project                       | No   |        | 4   |
| CodeCommit             | Repository                    | No   |        | 4   |
| CodeDeploy             | Application                   | No   |        | 4   |
| CodeDeploy             | DeploymentConfig              | No   |        | 4   |
| CodeDeploy             | DeploymentGroup               | No   |        | 4   |
| CodePipeline           | CustomActionType              | No   |        | 4   |
| CodePipeline           | Pipeline                      | No   |        | 4   |
| DataPipeline           | Pipeline                      | No   |        | 4   |
| DirectoryService       | MicrosoftAD                   | No   |        | 4   |
| DirectoryService       | SimpleAD                      | No   |        | 4   |
| Elasticsearch          | Domain                        | No   |        | 4   |
| EMR                    | Cluster                       | No   |        | 4   |
| EMR                    | InstanceGroupConfig           | No   |        | 4   |
| EMR                    | Step                          | No   |        | 4   |
| Events                 | Rule                          | No   |        | 4   |
| GameLift               | Alias                         | No   |        | 4   |
| GameLift               | Build                         | No   |        | 4   |
| GameLift               | Fleet                         | No   |        | 4   |
| IoT                    | Certificate                   | No   |        | 4   |
| IoT                    | Policy                        | No   |        | 4   |
| IoT                    | PolicyPrincipalAttachment     | No   |        | 4   |
| IoT                    | Thing                         | No   |        | 4   |
| IoT                    | ThingPrincipalAttachment      | No   |        | 4   |
| IoT                    | TopicRule                     | No   |        | 4   |
| OpsWorks               | App                           | No   |        | 4   |
| OpsWorks               | ElasticLoadBalancerAttachment | No   |        | 4   |
| OpsWorks               | Instance                      | No   |        | 4   |
| OpsWorks               | Layer                         | No   |        | 4   |
| OpsWorks               | Stack                         | No   |        | 4   |
| OpsWorks               | UserProfile                   | No   |        | 4   |
| OpsWorks               | Volume                        | No   |        | 4   |
| RDS                    | DBCluster                     | No   |        | 4   |
| RDS                    | DBClusterParameterGroup       | No   |        | 4   |
| RDS                    | DBInstance                    | No   |        | 4   |
| RDS                    | DBParameterGroup              | No   |        | 4   |
| RDS                    | DBSecurityGroup               | No   |        | 4   |
| RDS                    | DBSecurityGroupIngress        | No   |        | 4   |
| RDS                    | DBSubnetGroup                 | No   |        | 4   |
| RDS                    | EventSubscription             | No   |        | 4   |
| RDS                    | OptionGroup                   | No   |        | 4   |
| Redshift               | Cluster                       | No   |        | 4   |
| Redshift               | ClusterParameterGroup         | No   |        | 4   |
| Redshift               | ClusterSecurityGroup          | No   |        | 4   |
| Redshift               | ClusterSecurityGroupIngress   | No   |        | 4   |
| Redshift               | ClusterSubnetGroup            | No   |        | 4   |
| Route53                | HealthCheck                   | No   |        | 4   |
| Route53                | HostedZone                    | No   |        | 4   |
| Route53                | RecordSet                     | No   |        | 4   |
| Route53                | RecordSetGroup                | No   |        | 4   |
| SDB                    | Domain                        | No   |        | 4   |
| SSM                    | Association                   | No   |        | 4   |
| SSM                    | Document                      | No   |        | 4   |
| SSM                    | Parameter                     | No   |        | 4   |
| StepFunctions          | Activity                      | No   |        | 4   |
| StepFunctions          | StateMachine                  | No   |        | 4   |
| WAF                    | ByteMatchSet                  | No   |        | 4   |
| WAF                    | IPSet                         | No   |        | 4   |
| WAF                    | Rule                          | No   |        | 4   |
| WAF                    | SizeConstraintSet             | No   |        | 4   |
| WAF                    | SqlInjectionMatchSet          | No   |        | 4   |
| WAF                    | WebACL                        | No   |        | 4   |
| WAF                    | XssMatchSet                   | No   |        | 4   |
| WAFRegional            | ByteMatchSet                  | No   |        | 4   |
| WAFRegional            | IPSet                         | No   |        | 4   |
| WAFRegional            | Rule                          | No   |        | 4   |
| WAFRegional            | SizeConstraintSet             | No   |        | 4   |
| WAFRegional            | SqlInjectionMatchSet          | No   |        | 4   |
| WAFRegional            | WebACL                        | No   |        | 4   |
| WAFRegional            | WebACLAssociation             | No   |        | 4   |
| WAFRegional            | XssMatchSet                   | No   |        | 4   |
| WorkSpaces             | Workspace                     | No   |        | 4   |