# TODO

Incremental implementation plan for the reusable Keycloak Helm chart.

## 1. Project Setup

* [x] Create the Helm chart structure.
* [X] Add initial `values.yaml`.
* [x] Add chart-specific `_helpers.tpl`.
* [x] Add a basic chart `README.md`.
* [x] Add a pre-commit hook with at least `helm lint`.
* [x] Add `TODO.md`.
* [x] Add `keycloak/values.schema.json`.

## 2. Continue implementation

* [x] Refactor admin user credentials to use a secret.
  * [x] Check how to generate it randomly.
* [x] Refine the `keycloak/values.schema.json` definition: description, default values, required values, disable additional properties,helm in etc.
* [x] **Switch to the Keycloak CR**
* [ ] Refactor after switch to Keycloak CR:
  * [ ] `values.yaml` and `values.schema.json`.
  * [ ] Check if `NOTES.txt` requires further modifications.
  * [ ] `_helers.tpl`.
* [ ] Evaluate after switch to keycloak CR:
  * [ ] Usage of the `configmap.yaml`
  * [ ] Secrets usage.
* [ ] Investigate `values.yaml` generation from `values.schema.json`.
* [ ] Rethink the secret creation validation.
* [ ] Rethink the service account settings: `serviceAccount` and `keycloak.serviceAccountName`.
* [ ] Provide option to configure env vars using `envFrom` to allow the users to provide `configMaps` and `secrets`.
  * Could be useful to allow the users to provide existing not yet supported environment variables from keycloak. Additionally, allow custom ones.
* [ ] Implement `ingress`.

## 3. Investigate how to publish the chart

* [ ] CI/CD.
  * [ ] `semantic-release`.
* [ ] Publish.
* [ ] Registry.

## 4. Tests

* [ ] Investigate: how to add tests?
