# Decisions

This file is to document my decisions during the implementation of the charts.
They are not final, extendable and open for discussion.

## 0001 - Security First

### Credentials

There is no option to set clear text credentials in the `values.yaml` file.

## 0002 Keycloak Configuration

### Environment Variables

> Pending investigation to see if it really makes sense.

Initially, I want to always use Keycloak's environment variables to configure it when defining properties in `secrets` or `configMaps`.

## 003 _helpers.tpl

To prevent a huge `_helpers.tpl` file, logic that is specific to resources will be included within the same resource template.
