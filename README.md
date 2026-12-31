# bloodoas demo

Sample repository showing [BloodOAS](https://github.com/mddarmawan/bloodoas) running as a GitHub
Action on pull requests that change an OpenAPI spec, side by side with two other OpenAPI
compatibility actions.

## What is here

| File | Purpose |
|---|---|
| `openapi.yaml` | Demo Petstore spec (OpenAPI 3.0.3) with `$ref`, `allOf`, enums, nullable fields and parameters |
| `.github/workflows/compare.yaml` | Pull request workflow with three independent jobs: BloodOAS, oasdiff and openapi-changes |
| `bloodoas.yaml` | Policy file: `fail_on: error` and per-rule levels |

## The three checks

Each pull request that touches `openapi.yaml` runs three jobs on the same base and head specs:

| Job | Action | Notes |
|---|---|---|
| `BloodOAS` | `mddarmawan/bloodoas@v0.10.0` | Prints findings, writes a job summary, posts the Markdown report as a PR comment (`pull-requests: write`), fails on error-level findings. Never uploads specs. |
| `oasdiff` | `oasdiff/oasdiff-action/breaking@v0` | Runs `oasdiff breaking` with `fail-on: ERR`. `review: false` and an empty `github-token` keep it from uploading the comparison or posting a review link. |
| `openapi-changes` | `pb33f/openapi-changes@0bced19...` | Runs `openapi-changes` with `fail-on: breaking`, pinned to a reviewed commit as its docs require. Writes a job summary and an artifact report. |

Compare the check results on the same pull request:

- [PR #1, breaking change](https://github.com/mddarmawan/bloodoas-demo/pull/1): removes
  `DELETE /pets/{id}`, drops the `404` response, requires `status`, removes the `sold` enum value
  and sets `nullable: false` on `created_at`.
- [PR #2, safe change](https://github.com/mddarmawan/bloodoas-demo/pull/2): adds `GET /health` and
  an optional `notes` property.

The three tools implement different rule sets and output formats, so counts and wording differ.
The jobs are independent on purpose: each tool reports its own pass or fail status on the PR.

Benchmarks for BloodOAS against the two CLIs (wall time, memory, binary size) live in the
[bloodoas repository](https://github.com/mddarmawan/bloodoas#benchmark) and are reproducible with
`bench/run.sh`.

## Try it

Open a pull request that changes `openapi.yaml`, for example:

- remove an operation or a response status code
- add a required property to `NewPet`
- make `limit` required, or move it from `query` to `header`
- drop an enum value from `status`
- set `nullable: false` on `created_at`

The BloodOAS check fails and lists each finding. To make the revision compatible locally:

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
