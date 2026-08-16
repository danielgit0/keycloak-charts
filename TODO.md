# TODO

Incremental implementation plan for the reusable Keycloak Helm chart.

## 1. Project Setup

* [x] Create the Helm chart structure.
* [X] Add initial `values.yaml`.
* [x] Add chart-specific `_helpers.tpl`.
* [x] Add a basic chart `README.md`.
* [x] Add a pre-commit hook with at least `helm lint`.

## 2. Continue implementation

* [ ] Refactor admin user credentials to use a secret.
* [ ] Check how to generate it randomly.
