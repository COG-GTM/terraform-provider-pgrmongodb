# Terraform Provider pgrmongodb

## Prerequisites

- Go 1.25.14 or newer (`go.mod` sets `go 1.25.0` and `toolchain go1.25.14`; with the default `GOTOOLCHAIN=auto`, an older local Go downloads go1.25.14, and a newer one is used as is)

## Run provider tests

```shell
$ cd /path/to/terraform-provider-pgrmongodb
$ TF_ACC=1 TF_LOG=INFO TF_LOG_PATH=tflog go test -timeout 99999s -v ./...

$ # for a specific test only (example using TestAccPGRMongoDBAtlasContainers)
$ TF_ACC=1 TF_LOG=INFO TF_LOG_PATH=tflog go test -timeout 99999s -run '^TestAccPGRMongoDBAppFunction$' -v ./...
```

## Build provider

Run the following command to build and deploy the provider to your workstation.

```shell
$ make
```
