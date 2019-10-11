To bring up a new language for Pulumi - the following is required:
- [P0] Create a Pulumi SDK that is feature-parity with the `@pulumi/pulumi` SDK in https://github.com/pulumi/pulumi/tree/master/sdk.
- [P0] Create a language host
- [P0] Add `tfgen` support to https://github.com/pulumi/pulumi-terraform-bridge/tree/master/pkg/tfgen
- [P0] Package publishing automation for the langauge's package manager
- [P0] Add support to integration test harness in https://github.com/pulumi/pulumi/blob/master/pkg/testing/integration/program.go
- [P1] Add Kubernetes codegen support to https://github.com/pulumi/pulumi-kubernetes/tree/master/cmd/pulumi-gen-kubernetes
- [P1] 10 Examples in https://github.com/pulumi/examples
- [P1] Langauge docs in https://www.pulumi.com/docs/index.html
- [P2] All langchoose items in docs support the new language - in particular everything in https://www.pulumi.com/docs/intro/concepts/programming-model/.
