# Decisions

This file is to document my decisions during the implementation of the charts.
They are not final, extendable and open for discussion.

## 0001 - Security First

### Credentials

There is no option to set clear text credentials in the `values.yaml` file.

## 0002 Keycloak Configuration

### Environment Variables

Initially, I want to always use Keycloak's environment variables to configure it when defining properties in `secrets` or `configMaps`.
At the moment it seems to make more sense for simplicity, but it might make the implementation susceptible to changes from the Keycloak team. Additionally, I want to avoid having the complete list of Keycloak environment variables in the `StatefulSet` manifest as it won't be readable. After doing some research and comparing to other charts, it can be done, but in a single `ConfigMap` with a checksum to make sure that the `StafefulSet` will be updated when there are changes in the env variables.

### Health

Health will be enabled by default to be able to implement the probes using port 9000.

## 003 _helpers.tpl

> Pending investigation to see if it really makes sense or if it is a good practice.

To prevent a huge `_helpers.tpl` file, logic that is specific to resources will be included within the same resource template.
