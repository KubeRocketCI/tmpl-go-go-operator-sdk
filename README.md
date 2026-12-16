# tmpl-go-operator-sdk

KubeRocketCI template for a Kubernetes operator written in Go with [Operator SDK](https://sdk.operatorframework.io) (Kubebuilder `go/v4` layout).

It contains a working example API, `Hello` in group `demo.edp.epam.com/v1alpha1`, with a reconciler skeleton, CRD, RBAC, a controller test that runs against a real API server (envtest), and a Dockerfile. Rename or replace `Hello` with your own resource.

## Stack

| Component          | Version                                   |
| ------------------ | ----------------------------------------- |
| Go                 | 1.26 in `go.mod`, 1.27 in the image build |
| controller-runtime | 0.25                                      |
| Kubernetes API     | 0.37                                      |
| controller-gen     | 0.23                                      |
| kustomize          | 5.8                                       |
| golangci-lint      | 2.16                                      |
| Runtime image      | `gcr.io/distroless/static:nonroot`        |

Tool versions are set at the top of the `Makefile` and downloaded into `bin/` on first use.

## Develop

```sh
make manifests generate   # regenerate CRDs, RBAC and deepcopy code after changing types or markers
make test                 # unit and envtest tests (downloads Kubernetes test binaries)
make lint                 # golangci-lint
make run                  # run the controller against the cluster in your kubeconfig
```

Run `make help` for all targets.

## Deploy

```sh
make install                                           # install the CRDs
make docker-build docker-push IMG=<registry>/<name>:<tag>
make deploy IMG=<registry>/<name>:<tag>
make undeploy && make uninstall                        # remove everything
```

## Make it yours

1. Change the module path in `go.mod` and the `repo`, `projectName` and `domain` fields in `PROJECT`.
2. Replace the example API with `operator-sdk create api --group <group> --version <version> --kind <Kind> --resource --controller`.
3. Delete `api/v1alpha1/hello_types.go`, `internal/controller/hello_controller*.go` and the `config/samples` entry for it.

The Operator Lifecycle Manager bundle targets (`make bundle`) need `operator-sdk` installed locally.

## License

Apache License 2.0, see [LICENSE](LICENSE).
