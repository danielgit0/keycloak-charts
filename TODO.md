# TODO

Incremental implementation plan for the reusable Keycloak Helm chart.

## 1. Project Setup

* [x] Create the Helm chart structure.
* [X] Add initial `values.yaml`.
* [x] Add chart-specific `_helpers.tpl`.
* [x] Add a basic chart `README.md`.
* [x] Add a pre-commit hook with at least `helm lint`.
* [x] Add `TODO.md`.

## 2. Continue implementation

* [ ] Refactor admin user credentials to use a secret.
  * [ ] Check how to generate it randomly.

## 3. Investigate how to publish the chart

* [ ] CI/CD.
  * [ ] `semantic-release`.
* [ ] Publish.
* [ ] Registry.
