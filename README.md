# prt-workflow-run-scratch

Throwaway test repo for replacing `pull_request_target` workflows in
Pulumi provider repos with a `pull_request` trigger plus a
`workflow_run` handler. Nothing here is real; it will be deleted once
testing is done.

- `.github/workflows/pull-request.yml`: trigger, runs on fork PRs.
- `.github/workflows/community-moderation.yml`: handler, posts the
  "waiting for a maintainer" comment and the codegen warning.
- `sdk/` and `provider/cmd/pulumi-resource-x/schema.json`: stand-ins
  for generated SDK code and the provider schema.

## Test PRs

Open PRs from a fork. Useful shapes:

- Edit a file under `sdk/` only (expect the codegen warning).
- Edit `sdk/` and `schema.json` together (expect no warning).
- Change more than 100 files under `sdk/`, to exercise pagination:

  ```sh
  mkdir -p sdk/bulk
  for i in $(seq -w 1 150); do echo "// generated $i" > "sdk/bulk/file$i.ts"; done
  git add sdk/bulk && git commit -m "Add 150 SDK files"
  ```

  Put the `schema.json` edit last (files are listed alphabetically,
  so `provider/` lands on the first page; rename the bulk dir to sort
  after it if you want the schema change on a later page).
