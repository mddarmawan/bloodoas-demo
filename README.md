# bloodoas demo

Sample repository showing [bloodoas](https://github.com/mddarmawan/bloodoas) running as a GitHub
Action on pull requests that change an OpenAPI spec.

## What is here

| File | Purpose |
|---|---|
| `openapi.yaml` | Demo Petstore spec (OpenAPI 3.0.3) with `$ref`, `allOf`, enums, nullable fields and parameters |
| `.github/workflows/bloodoas.yaml` | Pull request workflow that runs `mddarmawan/bloodoas@v0.9.0` |
| `bloodoas.yaml` | Policy file: `fail_on: error` and per-rule levels |

## How the workflow works

On every pull request that touches `openapi.yaml`:

1. `actions/checkout` fetches the full history so `origin/<base-ref>` exists.
2. The bloodoas action downloads the pinned release binary for the runner.
3. It compares the base branch spec (`origin/main:openapi.yaml`, read with `git show`) against
   the pull request spec (`openapi.yaml`).
4. Findings print in the job log, a Markdown summary lands on the run page, and on pull requests
   the same summary is posted as a PR comment. The job fails if any breaking change is found.
5. Nothing is uploaded anywhere; the spec stays on the runner.

## Try it

Open a pull request that changes `openapi.yaml`, for example:

- remove an operation or a response status code
- add a required property to `NewPet`
- make `limit` required, or move it from `query` to `header`
- drop an enum value from `status`
- set `nullable: false` on `created_at`

The check fails and lists each finding. To make the revision compatible locally:

```sh
bloodoas fix origin/main:openapi.yaml openapi.yaml -o openapi.fixed.yaml
bloodoas check origin/main:openapi.yaml openapi.fixed.yaml
```

For a break you intend to ship, record it with a reason and an expiry date:

```sh
bloodoas bless operation-removed \
  --subject "DELETE /pets/{id}" \
  --reason "v2 removes deletes; clients migrate in Q1" \
  --until 2027-03-31
```

Commit the resulting `bloodoas.bless.yaml` and the check passes until the date passes.
