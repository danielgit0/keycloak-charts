# Keycloak Operator Helm Chart

A reusable Helm chart for installing and configuring Keycloak.

The goal of this project is to provide a simple, reusable Helm-based installation of Keycloak.

The chart is intended to be reusable across different Kubernetes environments and projects.

## Pre-requisites

* The Keycloak Operator is installed in the cluster.

## Goals

* Provide configurable operator settings through `values.yaml`.

## Non-Goals

This chart is not intended to:

* provision PostgreSQL or another database
* define application-specific Keycloak realms
* define application-specific clients

## Status

This project is currently under development. See [TODO.md](TODO.md) for the implementation plan.

## Development

See manifests without installing:
```shell
helm install --debug --dry-run keycloak ./keycloak
```

## Usage

Install keycloak
```shell
helm install keycloak ./keycloak \
  --namespace keycloak \
  --create-namespace
```
