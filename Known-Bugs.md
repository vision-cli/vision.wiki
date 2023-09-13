## 2023-07-31

- Default values aren't used even if they are available
	- `vision` Did not choose default `master` branch
	- If no value is provided for flags, it chooses default
	- Maarten branch not fixed
- TF Set of strings error when running `make init` - need to make `iam.tf:line-18:members` an array
- Change to `iam.tf:line-33: data.google_iam_policy.users_policy.policy_data`
- url_map backend service is missing
	- Fix: Need a LB 
	- `depends_on` missing inside `urlmap.tf`
- TF Failed to create database
	- `variables.tf:deletion_protection`
	- `point_in_time` recovery enabled when `backup` is disabled
	- Everything should be disabled for `dev`
	- `db.tf:39` should be `var.deletion_protection`
	- Also change name of `var.deletion_protection`
------

## 2023-08-03

- Missing instruction when running `vision gcp --help`
	- "Go to Google OAuth credentials the `redirect URI`"
- Inserting following secret `DEV_GCP_WORKLOAD_IDP`
	- should look like:
```
projects/XXX/locations/global/workloadIdentityPools/github-pool/providers/github-provider
```
- Missing instruction: 
	- "Go to Seed project and give the _Project Service Account_ `storage object list` rights"
- The service account doesn't have rights to the project.
	- Give the service account "owner rights"
	- But the service account should not need owner rights

---

## 2023-08-22

- [Possible bug] Vision incorrectly states path inside [service] gateway config yaml

---

## 2023-08-24

- When creating a new service, Vision should front load the gateway yaml routes with `/api/`
- `vision service` - Should we have Vision automatically run `make proto` and `make proxy` or should it be a documentation thing?
- `vision service` - when creating a service, Vision imports Go modules with duplicated project names `github.com/proj-name/proj-name/...` 
	- Also another weird error: producing `github.com/org/project-name/default/services/namespace/service/...` 
	- Should be `github.com/org/project-name/namespace/service/...` 
- `vision service` - when `vision service create`, it does not add a deploy job to the bottom of the service's Github Workflow files. For example
```yaml
#template
- name: Deploy latest image

run: gcloud run deploy <service-container-name> --region=<region> --image="<name-of-image-in-registry>"

# example
- name: Deploy latest image

run: gcloud run deploy gateway --region=europe-west2 --image="europe-west2-docker.pkg.dev/seed-00001/myproject/project.default.gateway:v1"
```

- in addition to the previous - rename step from "push image to registry" to "deploy image"
- `vision service create -> .github/workflows/infra.yml` - template error when creating the yaml. 
	- secret name error: produces the following, where secret injection should be `${{ secrets.DEV_GCP_WORKLOAD_IDP }}`. This is because of alphabetical sorting for prefixes
```

- name: Authenticate to Google Cloud
id: auth
uses: google-github-actions/auth@v0
with:
workload_identity_provider: ${{ secrets.GCP_WORKLOAD_IDP_DEV }}
service_account: ${{ secrets.GCP_SERV_ACCOUNT_DEV }}
token_format: access_token
```
- `vision service create -> /services/namespace/service/Makefile` mistake in the `request-remote:` command. The port is incorrect - it is (incorrectly) PORT `:433` and it should be PORT `:443`

---

## 2023-08-25

- `libs/go/persistence/jsonb/jsonb_bench_test.go:14` Vision doesn't update the test with the correct database name for the project. It is currently hard-coded to use `cerebro_apps`
- `vision service create myservice` 
	- does not auto populate gateway service with `MyserviceHost` environment variable in `config.go` 
	- Does not automatically populate `gateway/handlers.go` with the `myserviceproto.RegisterMyserviceHandlerFromEndpoint()` function

---

## 2023-09-13

### Using the `example_model.yml` does not provide a project name, even though the `project` field is populated
Intended behaviour:

- when creating a project with the template model `vision project create -t example_model.yml`, vision should create a project using the details found in the YAML file. 

Actual behaviour

- Vision throws the following error `FATAL!   missing project name` and quits
   