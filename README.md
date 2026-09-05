# Keycloak Helm Chart

A reusable Helm chart for installing and configuring Keycloak.

The goal of this project is to provide a simple, reusable Helm-based installation of Keycloak.

The chart is intended to be reusable across different Kubernetes environments and projects.

## Pre-requisites

* A kubernetes cluster.
* helm.

## Goals

* Provide configurable Keycloak CR settings through `values.yaml` to be able to easily configure kecyloak between environments.

## Non-Goals

This chart is not intended to:

* provision PostgreSQL or another database
* define application-specific Keycloak realms
* define application-specific clients

## Pre-requisites

* k8s cluster
* kubectl
* helm
* The Keycloak Operator is installed in the cluster.
```shell
kubectl create namespace keycloak
kubectl apply -k 'github.com/keycloak/keycloak-k8s-resources/kubernetes?ref=26.7.3'
```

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
  --namespace kc \
  --create-namespace
```
