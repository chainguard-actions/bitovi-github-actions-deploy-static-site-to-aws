<!-- markdownlint-disable -->

# Hardening Report: bitovi--github-actions-deploy-static-site-to-aws/v0.2.12

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **bitovi--github-actions-deploy-static-site-to-aws/v0.2.12** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yaml pins composite steps to mutable tags, not 40-char commit SHAs: 'uses: actions/checkout@v4' (line 125), 'uses: aws-actions/configure-aws-credentials@v4' (line 129), 'uses: hashicorp/setup-terraform@v3' (line 177).

Locations:

- `action.yaml:125`
- `action.yaml:129`
- `action.yaml:177`

### script-injection (severity: high)

Rule (a): an expression is placed straight into the 'Print result' run block: 'echo ${{ steps.apply.outputs.public_url }} >> $GITHUB_STEP_SUMMARY'. public_url comes from Terraform output, which is built from inputs such as aws_r53_domain_name, aws_r53_sub_domain_name and aws_site_bucket_name. Move it into an env var and expand it double-quoted.

Locations:

- `action.yaml:238`

### github-env-injection (severity: high)

The 'Terraform Apply' step pipes Terraform output to $GITHUB_OUTPUT with no sanitization: 'terraform ... output | grep public_url | sed ... >> $GITHUB_OUTPUT'. public_url is built from inputs (domain, sub-domain and bucket names), and the step does not strip newlines/CRs with printf '%s' ... | tr -d '\n\r' or use a random heredoc delimiter before the write.

Locations:

- `action.yaml:212`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection

**Notes:**

Pinned actions/checkout, aws-actions/configure-aws-credentials and hashicorp/setup-terraform to full commit SHAs, keeping the tag as a comment. Moved steps.apply.outputs.public_url into a PUBLIC_URL env var and quoted it where it is echoed into the step summary. The Terraform output is now captured in its own command (bash -eo pipefail, so a failure still stops the step as before), stripped of newlines and CRs, then written to $GITHUB_OUTPUT. Nothing was run to test these changes.

