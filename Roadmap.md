The Pulumi project share an overall roadmap that is tracked across projects via milestone tags on issues in each `pulumi` repository.

The next few milestones are generally well-understood, with future areas of investment not (yet) assigned a concrete timeframe.  Feedback on roadmap items is warmly encouraged - via either :thumbsup: on roadmap issues or via additional details/use-cases that should be considered in prioritizing investments.  Contributions of PRs to address future roadmap items is even more warmly encouraged!

All Pulumi projects version using Semantic Versioning.  All projects are currently pre-1.0, though the engine, CLI, service, and AWS/Azure/Kubernetes/GCP providers are all stable and used in production by many organizations.

For questions on the roadmap overall or on individual roadmap items or issues - please reach out on the issues or in the [Pulumi Community Slack](https://slack.pulumi.io/).

### M19 (November 2018)

- [x] [Python 3.6+](https://github.com/pulumi/pulumi/issues/1535)
- [x] [Cross-stack linking](https://github.com/pulumi/pulumi/issues/109)
- [x] [`awsinfra` support for ECS Services](https://github.com/pulumi/pulumi-aws-infra/issues/53)
- [x] GitLab login

### M20 (January 2019)

- [ ] [Enhanced secrets and checkpoint encryption](https://github.com/pulumi/pulumi/issues/1867)
- [ ] [`--json` support for CLI commands](https://github.com/pulumi/pulumi/issues/496)
- [ ] API documentation enhancements ([examples](https://github.com/pulumi/pulumi-terraform/issues/306), [Python support](https://github.com/pulumi/docs/issues/630))
- [ ] BitBucket login
- [ ] Pulumi service webhooks

### Future
- [Declarative configuration](https://github.com/pulumi/pulumi/issues/1052)
- Support S3, Azure Blob state backends
- Support .NET and Java
- Support for native test frameworks
- Analyzers and Query model
- Overhaul `cloud` for true cross-cloud infrastructure definition
- High level libraries (like `awsinfra`) for Azure, GCP and Kubernetes
- Alicloud (and additional new cloud providers)
- Lifecycle hooks and enhanced workflow integration
- Enterprise on-premise installer
- Pulumi 1.0