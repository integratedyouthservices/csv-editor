# Deployment

The CSV editor runs in the 988 Atlas environments only. There is no dev deployment.

| Environment | Infrastructure repo | Variable |
|---|---|---|
| nprod | `iys-prj-collab-988-atlas-nprod` | `csv_editor_image` |
| prod | `iys-prj-collab-988-atlas-prod` | `csv_editor_image` |

Images are published to `ghcr.io/integratedyouthservices/csv-editor`.

## Releasing to nprod

Create a GitHub release with a tag like `v1.2.0`.

That builds and pushes `csv-editor:v1.2.0`, then opens a pull request against
`iys-prj-collab-988-atlas-nprod` updating `csv_editor_image`. Merging the pull
request deploys it. Nothing deploys until someone merges.

To rebuild without cutting a release, run **Build CSV editor** from the Actions tab.
The image is tagged with the commit instead.

## Promoting to prod

Run **Promote CSV editor to prod** from the Actions tab.

It takes whatever image is currently deployed in nprod, confirms it exists in the
registry, and opens a pull request against the prod repo. Leave the tag field blank
unless you need a specific image.

nprod is shared with the rest of 988, so anything released here is visible to that
work before it reaches prod.

## Rolling back

Set `csv_editor_image` back to the previous tag in that environment's
`infra.auto.tfvars` and merge. Old images stay in the registry.

## One rule

Never reuse a release tag. The image tag would not change, so Terraform sees nothing
to do and the old image keeps running.
