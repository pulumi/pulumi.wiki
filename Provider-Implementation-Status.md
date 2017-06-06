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

| Provider | Category               | Resource                      | Done        | Target Milestone | Priority |
|----------|------------------------|-------------------------------|-------------|------------------|----------|
| AWS      | EC2                    | Instance                      | Yes         | 0.1              | 1        |
| AWS      | EC2                    | SecurityGroup                 | Yes         | 0.1              | 1        |
| AWS      | IAM                    | Role                          | Yes         | 0.1              | 1        |
| AWS      | S3                     | Bucket                        | Yes         | 0.1              | 1        |
| AWS      | S3                     | Object                        | Yes         | 0.1              | 1        |
| AWS      | ApiGateway             | Deployment                    | Yes         | 0.2              | 1        |
| AWS      | ApiGateway             | RestApi                       | Yes         | 0.2              | 1        |
| AWS      | ApiGateway             | Stage                         | Yes         | 0.2              | 1        |
| AWS      | DynamoDB               | Table                         | Yes         | 0.2              | 1        |
| AWS      | ElasticBeanstalk       | Application                   | Yes         | 0.2              | 1        |
| AWS      | ElasticBeanstalk       | ApplicationVersion            | Yes         | 0.2              | 1        |
| AWS      | ElasticBeanstalk       | Environment                   | Yes         | 0.2              | 1        |
| AWS      | Lambda                 | Function                      | Yes         | 0.2              | 1        |
| AWS      | Lambda                 | Permission                    | No          | 0.3              | 1        |
| AWS      | ApplicationAutoScaling | ScalableTarget                | No          | 0.5              | 2        |
| AWS      | ApplicationAutoScaling | ScalingPolicy                 | No          | 0.5              | 2        |
| AWS      | AutoScaling            | AutoScalingGroup              | No          | 0.5              | 2        |
| AWS      | AutoScaling            | LaunchConfiguration           | No          | 0.5              | 2        |
| AWS      | EC2                    | InternetGateway               | No          | 0.5              | 2        |
| AWS      | EC2                    | Route                         | No          | 0.5              | 2        |
| AWS      | EC2                    | RouteTable                    | No          | 0.5              | 2        |
| AWS      | EC2                    | SecurityGroupEgress           | No          | 0.5              | 2        |
| AWS      | EC2                    | SecurityGroupIngress          | No          | 0.5              | 2        |
| AWS      | EC2                    | Subnet                        | No          | 0.5              | 2        |
| AWS      | EC2                    | SubnetRouteTableAssociation   | No          | 0.5              | 2        |
| AWS      | EC2                    | VPC                           | No          | 0.5              | 2        |
| AWS      | EC2                    | VPCGatewayAttachment          | No          | 0.5              | 2        |
| AWS      | ECS                    | Cluster                       | No          | 0.5              | 2        |
| AWS      | ECS                    | Service                       | No          | 0.5              | 2        |
| AWS      | ECS                    | TaskDefinition                | No          | 0.5              | 2        |
| AWS      | ElasticLoadBalancingV2 | Listener                      | No          | 0.5              | 2        |
| AWS      | ElasticLoadBalancingV2 | ListenerRule                  | No          | 0.5              | 2        |
| AWS      | ElasticLoadBalancingV2 | LoadBalancer                  | No          | 0.5              | 2        |
| AWS      | ElasticLoadBalancingV2 | TargetGroup                   | No          | 0.5              | 2        |
| AWS      | IAM                    | InstanceProfile               | Yes         | 0.5              | 2        |
| AWS      | Logs                   | LogGroup                      | No          | 0.5              | 2        |
| AWS      | CloudWatch             | Alarm                         | No          |                  | 2        |
| AWS      | ECR                    | Repository                    | No          |                  | 2        |
| AWS      | ElasticLoadBalancing   | LoadBalancer                  | No          |                  | 2        |
| AWS      | KMS                    | Alias                         | No          |                  | 2        |
| AWS      | KMS                    | Key                           | No          |                  | 2        |
| AWS      | Logs                   | LogStream                     | No          |                  | 2        |
| AWS      | Logs                   | MetricFilter                  | No          |                  | 2        |
| AWS      | Logs                   | SubscriptionFilter            | No          |                  | 2        |
| AWS      | SNS                    | Subscription                  | No          |                  | 2        |
| AWS      | SNS                    | Topic                         | No          |                  | 2        |
| AWS      | SNS                    | TopicPolicy                   | No          |                  | 2        |
| AWS      | SQS                    | Queue                         | No          |                  | 2        |
| AWS      | SQS                    | QueuePolicy                   | No          |                  | 2        |
| AWS      | EFS                    | FileSystem                    | No          | 0.5              | 3        |
| AWS      | EFS                    | MountTarget                   | No          | 0.5              | 3        |
| AWS      | AutoScaling            | LifecycleHook                 | No          |                  | 3        |
| AWS      | AutoScaling            | ScalingPolicy                 | No          |                  | 3        |
| AWS      | AutoScaling            | ScheduledAction               | No          |                  | 3        |
| AWS      | CertificateManager     | Certificate                   | No          |                  | 3        |
| AWS      | Cognito                | IdentityPool                  | No          |                  | 3        |
| AWS      | Cognito                | IdentityPoolRoleAttachment    | No          |                  | 3        |
| AWS      | Cognito                | UserPool                      | No          |                  | 3        |
| AWS      | Cognito                | UserPoolClient                | No          |                  | 3        |
| AWS      | Cognito                | UserPoolGroup                 | No          |                  | 3        |
| AWS      | Cognito                | UserPoolUser                  | No          |                  | 3        |
| AWS      | Cognito                | UserPoolUserToGroupAttachment | No          |                  | 3        |
| AWS      | Config                 | ConfigRule                    | No          |                  | 3        |
| AWS      | Config                 | ConfigurationRecorder         | No          |                  | 3        |
| AWS      | Config                 | DeliveryChannel               | No          |                  | 3        |
| AWS      | EC2                    | CustomerGateway               | No          |                  | 3        |
| AWS      | EC2                    | DHCPOptions                   | No          |                  | 3        |
| AWS      | EC2                    | EIP                           | No          |                  | 3        |
| AWS      | EC2                    | EIPAssociation                | No          |                  | 3        |
| AWS      | EC2                    | FlowLog                       | No          |                  | 3        |
| AWS      | EC2                    | Host                          | No          |                  | 3        |
| AWS      | EC2                    | NatGateway                    | No          |                  | 3        |
| AWS      | EC2                    | NetworkAcl                    | No          |                  | 3        |
| AWS      | EC2                    | NetworkAclEntry               | No          |                  | 3        |
| AWS      | EC2                    | NetworkInterface              | No          |                  | 3        |
| AWS      | EC2                    | NetworkInterfaceAttachment    | No          |                  | 3        |
| AWS      | EC2                    | PlacementGroup                | No          |                  | 3        |
| AWS      | EC2                    | SpotFleet                     | No          |                  | 3        |
| AWS      | EC2                    | SubnetCidrBlock               | No          |                  | 3        |
| AWS      | EC2                    | SubnetNetworkAclAssociation   | No          |                  | 3        |
| AWS      | EC2                    | Volume                        | No          |                  | 3        |
| AWS      | EC2                    | VolumeAttachment              | No          |                  | 3        |
| AWS      | EC2                    | VPCCidrBlock                  | No          |                  | 3        |
| AWS      | EC2                    | VPCDHCPOptionsAssociation     | No          |                  | 3        |
| AWS      | EC2                    | VPCEndpoint                   | No          |                  | 3        |
| AWS      | EC2                    | VPCPeeringConnection          | No          |                  | 3        |
| AWS      | EC2                    | VPNConnection                 | No          |                  | 3        |
| AWS      | EC2                    | VPNConnectionRoute            | No          |                  | 3        |
| AWS      | EC2                    | VPNGateway                    | No          |                  | 3        |
| AWS      | EC2                    | VPNGatewayRoutePropagation    | No          |                  | 3        |
| AWS      | ElastiCache            | CacheCluster                  | No          |                  | 3        |
| AWS      | ElastiCache            | ParameterGroup                | No          |                  | 3        |
| AWS      | ElastiCache            | ReplicationGroup              | No          |                  | 3        |
| AWS      | ElastiCache            | SecurityGroup                 | No          |                  | 3        |
| AWS      | ElastiCache            | SecurityGroupIngress          | No          |                  | 3        |
| AWS      | ElastiCache            | SubnetGroup                   | No          |                  | 3        |
| AWS      | ElasticBeanstalk       | ConfigurationTemplate         | No          |                  | 3        |
| AWS      | IAM                    | AccessKey                     | No          |                  | 3        |
| AWS      | IAM                    | Group                         | No          |                  | 3        |
| AWS      | IAM                    | ManagedPolicy                 | No          |                  | 3        |
| AWS      | IAM                    | Policy                        | No          |                  | 3        |
| AWS      | IAM                    | User                          | No          |                  | 3        |
| AWS      | IAM                    | UserToGroupAddition           | No          |                  | 3        |
| AWS      | Kinesis                | Stream                        | No          |                  | 3        |
| AWS      | KinesisFirehose        | DeliveryStream                | No          |                  | 3        |
| AWS      | Lambda                 | EventSourceMapping            | No          |                  | 3        |
| AWS      | Lambda                 | Alias                         | No          |                  | 3        |
| AWS      | Lambda                 | Version                       | No          |                  | 3        |
| AWS      | Logs                   | Destination                   | No          |                  | 3        |
| AWS      | S3                     | BucketPolicy                  | No          |                  | 3        |
| AWS      | ApiGateway             | Account                       | No          |                  | 4        |
| AWS      | ApiGateway             | ApiKey                        | No          |                  | 4        |
| AWS      | ApiGateway             | Authorizer                    | No          |                  | 4        |
| AWS      | ApiGateway             | BasePathMapping               | No          |                  | 4        |
| AWS      | ApiGateway             | ClientCertificate             | No          |                  | 4        |
| AWS      | ApiGateway             | Method                        | No          |                  | 4        |
| AWS      | ApiGateway             | Model                         | No          |                  | 4        |
| AWS      | ApiGateway             | Resource                      | No          |                  | 4        |
| AWS      | ApiGateway             | UsagePlan                     | No          |                  | 4        |
| AWS      | ApiGateway             | UsagePlanKey                  | No          |                  | 4        |
| AWS      | CloudFormation         | Authentication                | No          |                  | 4        |
| AWS      | CloudFormation         | CustomResource                | No          |                  | 4        |
| AWS      | CloudFormation         | Init                          | No          |                  | 4        |
| AWS      | CloudFormation         | Interface                     | No          |                  | 4        |
| AWS      | CloudFormation         | Stack                         | No          |                  | 4        |
| AWS      | CloudFormation         | WaitCondition                 | No          |                  | 4        |
| AWS      | CloudFormation         | WaitConditionHandle           | No          |                  | 4        |
| AWS      | CloudFront             | Distribution                  | No          |                  | 4        |
| AWS      | CloudTrail             | Trail                         | No          |                  | 4        |
| AWS      | CodeBuild              | Project                       | No          |                  | 4        |
| AWS      | CodeCommit             | Repository                    | No          |                  | 4        |
| AWS      | CodeDeploy             | Application                   | No          |                  | 4        |
| AWS      | CodeDeploy             | DeploymentConfig              | No          |                  | 4        |
| AWS      | CodeDeploy             | DeploymentGroup               | No          |                  | 4        |
| AWS      | CodePipeline           | CustomActionType              | No          |                  | 4        |
| AWS      | CodePipeline           | Pipeline                      | No          |                  | 4        |
| AWS      | DataPipeline           | Pipeline                      | No          |                  | 4        |
| AWS      | DirectoryService       | MicrosoftAD                   | No          |                  | 4        |
| AWS      | DirectoryService       | SimpleAD                      | No          |                  | 4        |
| AWS      | Elasticsearch          | Domain                        | No          |                  | 4        |
| AWS      | EMR                    | Cluster                       | No          |                  | 4        |
| AWS      | EMR                    | InstanceGroupConfig           | No          |                  | 4        |
| AWS      | EMR                    | Step                          | No          |                  | 4        |
| AWS      | Events                 | Rule                          | No          |                  | 4        |
| AWS      | GameLift               | Alias                         | No          |                  | 4        |
| AWS      | GameLift               | Build                         | No          |                  | 4        |
| AWS      | GameLift               | Fleet                         | No          |                  | 4        |
| AWS      | IoT                    | Certificate                   | No          |                  | 4        |
| AWS      | IoT                    | Policy                        | No          |                  | 4        |
| AWS      | IoT                    | PolicyPrincipalAttachment     | No          |                  | 4        |
| AWS      | IoT                    | Thing                         | No          |                  | 4        |
| AWS      | IoT                    | ThingPrincipalAttachment      | No          |                  | 4        |
| AWS      | IoT                    | TopicRule                     | No          |                  | 4        |
| AWS      | OpsWorks               | App                           | No          |                  | 4        |
| AWS      | OpsWorks               | ElasticLoadBalancerAttachment | No          |                  | 4        |
| AWS      | OpsWorks               | Instance                      | No          |                  | 4        |
| AWS      | OpsWorks               | Layer                         | No          |                  | 4        |
| AWS      | OpsWorks               | Stack                         | No          |                  | 4        |
| AWS      | OpsWorks               | UserProfile                   | No          |                  | 4        |
| AWS      | OpsWorks               | Volume                        | No          |                  | 4        |
| AWS      | RDS                    | DBCluster                     | No          |                  | 4        |
| AWS      | RDS                    | DBClusterParameterGroup       | No          |                  | 4        |
| AWS      | RDS                    | DBInstance                    | No          |                  | 4        |
| AWS      | RDS                    | DBParameterGroup              | No          |                  | 4        |
| AWS      | RDS                    | DBSecurityGroup               | No          |                  | 4        |
| AWS      | RDS                    | DBSecurityGroupIngress        | No          |                  | 4        |
| AWS      | RDS                    | DBSubnetGroup                 | No          |                  | 4        |
| AWS      | RDS                    | EventSubscription             | No          |                  | 4        |
| AWS      | RDS                    | OptionGroup                   | No          |                  | 4        |
| AWS      | Redshift               | Cluster                       | No          |                  | 4        |
| AWS      | Redshift               | ClusterParameterGroup         | No          |                  | 4        |
| AWS      | Redshift               | ClusterSecurityGroup          | No          |                  | 4        |
| AWS      | Redshift               | ClusterSecurityGroupIngress   | No          |                  | 4        |
| AWS      | Redshift               | ClusterSubnetGroup            | No          |                  | 4        |
| AWS      | Route53                | HealthCheck                   | No          |                  | 4        |
| AWS      | Route53                | HostedZone                    | No          |                  | 4        |
| AWS      | Route53                | RecordSet                     | No          |                  | 4        |
| AWS      | Route53                | RecordSetGroup                | No          |                  | 4        |
| AWS      | SDB                    | Domain                        | No          |                  | 4        |
| AWS      | SSM                    | Association                   | No          |                  | 4        |
| AWS      | SSM                    | Document                      | No          |                  | 4        |
| AWS      | SSM                    | Parameter                     | No          |                  | 4        |
| AWS      | StepFunctions          | Activity                      | No          |                  | 4        |
| AWS      | StepFunctions          | StateMachine                  | No          |                  | 4        |
| AWS      | WAF                    | ByteMatchSet                  | No          |                  | 4        |
| AWS      | WAF                    | IPSet                         | No          |                  | 4        |
| AWS      | WAF                    | Rule                          | No          |                  | 4        |
| AWS      | WAF                    | SizeConstraintSet             | No          |                  | 4        |
| AWS      | WAF                    | SqlInjectionMatchSet          | No          |                  | 4        |
| AWS      | WAF                    | WebACL                        | No          |                  | 4        |
| AWS      | WAF                    | XssMatchSet                   | No          |                  | 4        |
| AWS      | WAFRegional            | ByteMatchSet                  | No          |                  | 4        |
| AWS      | WAFRegional            | IPSet                         | No          |                  | 4        |
| AWS      | WAFRegional            | Rule                          | No          |                  | 4        |
| AWS      | WAFRegional            | SizeConstraintSet             | No          |                  | 4        |
| AWS      | WAFRegional            | SqlInjectionMatchSet          | No          |                  | 4        |
| AWS      | WAFRegional            | WebACL                        | No          |                  | 4        |
| AWS      | WAFRegional            | WebACLAssociation             | No          |                  | 4        |
| AWS      | WAFRegional            | XssMatchSet                   | No          |                  | 4        |
| AWS      | WorkSpaces             | Workspace                     | No          |                  | 4        |