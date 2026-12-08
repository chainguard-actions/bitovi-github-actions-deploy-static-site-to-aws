<!-- markdownlint-disable -->

# Hardening Report: bitovi--github-actions-deploy-static-site-to-aws/v0.2.11

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **bitovi--github-actions-deploy-static-site-to-aws/v0.2.11** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

These composite steps point at mutable tags instead of 40-character commit SHAs: 'uses: actions/checkout@v4' (line 125), 'uses: aws-actions/configure-aws-credentials@v4' (line 129) and 'uses: hashicorp/setup-terraform@v3' (line 177).

Locations:

- `action.yaml:125`
- `action.yaml:129`
- `action.yaml:177`

### script-injection (severity: high)

Rule (a), direct expression interpolation: the 'Print result' step puts a ${{ }} expression straight into its run script: 'echo ${{ steps.apply.outputs.public_url }} >> $GITHUB_STEP_SUMMARY'. The value comes from Terraform output built from inputs such as the domain and subdomain names. Pass it through an env var and expand it in double quotes instead.

Locations:

- `action.yaml:238`

### github-env-injection (severity: high)

The 'Terraform Apply' step writes Terraform output straight to $GITHUB_OUTPUT: 'terraform ... output | grep public_url | sed ... >> $GITHUB_OUTPUT'. public_url is built from workflow inputs (domain and subdomain names, bucket name). The value is not passed through printf '%s' ... | tr -d '\n\r' first, and it is not written between random heredoc delimiters.

Locations:

- `action.yaml:212`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection

**Notes:**

Pinned actions/checkout, aws-actions/configure-aws-credentials and hashicorp/setup-terraform to their full commit SHAs, with the tag kept in a trailing comment. The 'Print result' step now gets public_url through an env var (PUBLIC_URL) and expands it as "$PUBLIC_URL" in double quotes. The 'Terraform Apply' step now saves the terraform output|grep|sed result to a variable first. The pipeline's exit status still stops the step on failure, as before. Each line of that result has newlines stripped with printf '%s' | tr -d '\n\r' before it is written to "$GITHUB_OUTPUT". These edits have not been run or tested.

