# NOTE: Check out the official [Pulumi Roadmap Board](https://github.com/orgs/pulumi/projects/44).  This page has been replaced with that board going forward.

The Pulumi project shares an overall roadmap that is tracked across projects via milestone tags on issues in each `pulumi` repository.

The next few milestones are generally well-understood, with future areas of investment not (yet) assigned a concrete timeframe.  Feedback on roadmap items is warmly encouraged - via either :thumbsup: on roadmap issues or via additional details/use-cases that should be considered in prioritizing investments.  Contributions of PRs to address future roadmap items is even more warmly encouraged!

All Pulumi projects version using Semantic Versioning.  Breaking changes may occur between major versions, but will not in general occur between minor versions (except in rare cases which will be called out in CHANGELOGs). In general, the core Pulumi CLI and SDKs releases a minor version every 2 weeks, and providers and other packages release minor versions when meaningful changes are made.

For questions on the roadmap overall or on individual roadmap items or issues - please reach out on the issues or in the [Pulumi Community Slack](https://slack.pulumi.io/).

### M19 (November 2018)

- [x] [Python 3.6+](https://github.com/pulumi/pulumi/issues/1535)
- [x] [Cross-stack linking](https://github.com/pulumi/pulumi/issues/109)
- [x] [`awsinfra` support for ECS Services](https://github.com/pulumi/pulumi-aws-infra/issues/53)
- [x] GitLab login

### M20 (February 2019)

- [x] [`--json` support for CLI commands](https://github.com/pulumi/pulumi/issues/496)
- [x] API documentation enhancements ([examples](https://github.com/pulumi/pulumi-terraform/issues/306), [Python support](https://github.com/pulumi/docs/issues/630))
- [x] BitBucket login
- [x] Pulumi service webhooks
- [x] Broad improvements for Python support in Pulumi

### M21 (March 2019)

- [x] Email login
- [x] [`pulumi stack rename` to rename a stack](https://github.com/pulumi/pulumi/issues/2402)
- [x] [Add a CloudFlare provider](https://github.com/pulumi/pulumi-cloudflare)
- [x] [Support `deleteBeforeReplace` on resources](https://github.com/pulumi/pulumi/issues/1620)
- [x] [Make `Output` easier to use in common cases](https://github.com/pulumi/pulumi/issues/2206)

### M22 (April 2019)

- [x] [Simple Google Cloud Functions event handlers](https://github.com/pulumi/pulumi-gcp/pull/121)
- [x] [Support S3, Azure Blob state backends](https://github.com/pulumi/pulumi/pull/2455)
- [x] [Add a Linode provider](https://github.com/pulumi/pulumi-linode)
- [x] [Add a AzureAD provider](https://github.com/pulumi/pulumi-azuread)
- [x] [Add a NewRelic provider](https://github.com/pulumi/pulumi-newrelic)
- [x] [Enhanced API Gateway support in `awsx`](https://blog.pulumi.com/protecting-your-apis-with-lambda-authorizers-and-pulumi)
- [x] Full Python support in `pulumi-kubernetes`

### M23 (May 2019)
- [x] [Add a MySQL provider](https://github.com/pulumi/pulumi-mysql)
- [x] [Add serverless support for Azure](https://blog.pulumi.com/serverless-as-simple-callbacks-with-pulumi-and-azure-functions)
- [x] [Azure DevOps Pipeline Task](https://blog.pulumi.com/ci/cd-made-easy-with-pulumi-and-azure-pipelines)
- [x] [Enhanced secrets and checkpoint encryption](https://github.com/pulumi/pulumi/issues/1867)
- [x] Terraform Remote State Reference
- [x] SCIM support in Pulumi Console SSO

### M24 (June 2019)
- [x] [Resource renaming](https://github.com/pulumi/pulumi/issues/458)
- [x] [Custom Timeouts](https://github.com/pulumi/pulumi/issues/2655)
- [x] On-premises support for Pulumi Enterprise

### M25 (July 2019)
- [x] [Resource import/adoption](https://github.com/pulumi/pulumi/issues/1662)
- [x] [Unit testing](https://www.pulumi.com/blog/unit-testing-infrastructure-in-nodejs-and-mocha/)
- [x] [Python Dynamic Provider](https://github.com/pulumi/pulumi/issues/2902)
- [x] [Cloud-backed secrets (AWS KMS, Azyre KeyVault, Google Cloud KMS, HashiCorp Vault)](https://github.com/pulumi/pulumi/pull/2994)

### M26 (August 2019)
- [x] Synchronous `.getXYZ` methods
- [x] Python SDK partiy
- [x] Improved API docs

### M27 (September 2019)
- [x] Pulumi 1.0
- [x] [Transformations](https://github.com/pulumi/pulumi/pull/3174)

### M28 (October 2019)
- [x] [Richer configuration values](https://github.com/pulumi/pulumi/issues/2306)

### M29 (November 2019)
- [x] .NET Support
- [x] Targeted updates (`--target`)
- [x] Forced replacements (`--replace` and `--target-replace`)
- [x] Introduce `kubernetesx` package for highly-productive Kubernetes development
- [x] [`pulumi query` for operational query as code](https://github.com/pulumi/pulumi/issues/2601)

### M30 (December 2019)
- [x] Policy as Code
- [x] Watch mode

### M31 (January 2020)
- [x] Performance improvements
- [x] Updated Go programming model
- [x] Generate YAML from Kubernetes provider

### M32 (January 2020)
- [x] Export specific state file version
- [x] Kubernetes support for Go

### M33 (February 2020)
- [x] Overhaul of Resource API Docs

### April 2020
- [x] Pulumi 2.0
- [x] GA of .NET support
- [x] GA of Go support
- [x] GA of Policy as Code
- [x] New providers for GitHub, MongoDB

### May 2020
- [x] [tf2pulumi support for Python](https://github.com/pulumi/tf2pulumi/issues/98)
- [x] [tf2pulumi support for HCL2](https://github.com/pulumi/tf2pulumi/issues/136)
- [x] Improved CLI performance
- [x] New provider for Auth0

### June 2020
- [x] Improved Pulumi Docker Images
- [x] Spinnaker Integration
- [x] New provider for Azure DevOps

### July 2020
- [x] Kustomize Support

### August 2020
- [x] Change Secrets Provider
- [x] New Pulumi Kubernetes Operator
- [x] Strongly-typed CRDs for Kubernetes
- [x] Convert Kubernetes YAML to Pulumi
- [x] OPA support for Pulumi CrossGuard

### September 2020
- [x] Python Tooling Improvements
- [x] Pulumi GitLab App
- [x] [Native Azure Provider](https://www.pulumi.com/blog/announcing-nextgen-azure-provider/)

### October 2020
- [x] [Automation API](https://www.pulumi.com/blog/automation-api/)
- [x] Improved Previews (https://www.pulumi.com/blog/improved-preview-experience/)

### November 2020
- [x] [`pulumi import`](https://www.pulumi.com/blog/pulumi-import-generate-iac-for-existing-cloud-resources/)

### December 2020
- [x] [Cross-language enum support](https://www.pulumi.com/blog/announcing-enum-support/)
- [x] [CI/CD Integration Assistant](https://www.pulumi.com/blog/infrastructure-ci-cd-with-github-actions-and-pulumi/)

### January 2021
- [x] [EKS package in all languages](https://www.pulumi.com/blog/create-eks-clusters-in-your-favorite-language/)
- [x] [SOC 2 certification for the Pulumi Service](https://www.pulumi.com/blog/pulumis-soc-2-milestone/) 

### February 2021
- [x] [Automation API for Python](https://www.pulumi.com/blog/automation-api-python/)

### March 2021
- [x] [Pulumi GitHub Action v2](https://www.pulumi.com/blog/supercharging-our-github-action-with-the-pulumi-automation-api/)
- [x] [Automation API for .NET](https://www.pulumi.com/blog/automation-api-dotnet/)
- [x] [SAML SSO and SCIM support in Pulumi Service](https://www.pulumi.com/blog/easily-bring-your-team-to-pulumi/)
- [x] [Default sensitive values to secrets](https://www.pulumi.com/blog/keep-your-secrets-secure-by-default/)
- [x] [Self-managed backend locking support](https://github.com/pulumi/pulumi/pull/2697)

### April 2021
- [x] [Pulumi 3.0](https://www.pulumi.com/blog/pulumi-3-0/)
- [x] [Native Google Cloud Provider Preview](https://www.pulumi.com/blog/pulumiup-google-native-provider/)
- [x] [Native Azure Provider GA](https://www.pulumi.com/blog/pulumiup-native-providers/)
- [x] [Automation API GA](https://www.pulumi.com/blog/pulumiup-automation-api-ga/)
- [x] [Pulumi Packages](https://www.pulumi.com/blog/pulumiup-pulumi-packages-multi-language-components/)

### May 2021
- [x] Pulumi Self-Hosted support for Azure and Minio

### June 2021
- [x] [Consumption-based pricing for Pulumi Team and Pulumi Enterprise](https://www.pulumi.com/blog/announcing-new-usage-based-pricing-for-your-whole-team/)

### July 2021
- [x] [`replaceOnChanges` Resource Option](https://www.pulumi.com/docs/intro/concepts/resources/#replaceonchanges)

### August 2021
- [ ] [Helm `Release` resource](https://github.com/pulumi/pulumi-kubernetes/issues/1092)
- [ ] [Constrain to Preview](https://github.com/pulumi/pulumi/issues/2318)
- [ ] [Self-managed backend improvements](https://github.com/pulumi/pulumi/issues/4605)

### Q4 2021
- [ ] [Custom update and delete hooks (e.g. provisioners)](https://github.com/pulumi/pulumi/issues/1691)

### Backlog
- [Java Support](https://github.com/pulumi/pulumi/issues/1539)
- [Ruby Support](https://github.com/pulumi/pulumi/issues/132)
- [PowerShell Support](https://github.com/pulumi/pulumi/issues/3473)
- [Service account tokens for the Pulumi Service](https://github.com/pulumi/pulumi/issues/2742)
- [Debugging](https://github.com/pulumi/pulumi/issues/1372)
- High level libraries (like `awsx`) for Azure and GCP
- [`awsx` for Python, Go, .NET](https://github.com/pulumi/pulumi-awsx/issues/308)
- Overhaul `cloud` for true cross-cloud infrastructure definition
- [Hierarchical Config](https://github.com/pulumi/pulumi/issues/2307)
- [Manage nested stacks](https://github.com/pulumi/pulumi/issues/2209)
- [Default provider configuration](https://github.com/pulumi/pulumi/issues/2059)
