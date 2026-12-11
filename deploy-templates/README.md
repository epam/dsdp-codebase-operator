# codebase-operator

![Version: 2.28.0](https://img.shields.io/badge/Version-2.28.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 2.28.0](https://img.shields.io/badge/AppVersion-2.28.0-informational?style=flat-square)

Wrapper Helm chart for codebase-operator from KRCI

**Homepage:** <https://github.com/epam/dsdp-codebase-operator>

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| DEV Team |  |  |

## Source Code

* <https://github.com/epam/dsdp-codebase-operator>

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://epam.github.io/edp-helm-charts/stable | codebase-operator | 2.29.1 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| codebase-operator.imagePullSecrets | list | `[{"name":"regcred"}]` | Optional array of imagePullSecrets containing private registry credentials # Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry |
| codebase-operator.telemetryEnabled | bool | `false` | Flag to enable/disable telemetry |
