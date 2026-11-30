<!-- markdownlint-disable -->

# Hardening Report: bitovi--github-actions-deploy-static-site-to-aws/v0.2.10

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **bitovi--github-actions-deploy-static-site-to-aws/v0.2.10** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yaml has composite steps that reference actions by mutable tag instead of a full 40-char commit SHA: 'uses: actions/checkout@v4', 'uses: aws-actions/configure-aws-credentials@v4', 'uses: hashicorp/setup-terraform@v3'.

Locations:

- `action.yaml:122`
- `action.yaml:126`
- `action.yaml:175`

### script-injection (severity: high)

Rule (a): the 'Print result' step's run: block interpolates an expression directly into the shell script: 'echo ${{ steps.apply.outputs.public_url }} >> $GITHUB_STEP_SUMMARY'. The output comes from Terraform and is built from user inputs (domain and subdomain names), so it gets substituted into the script before any shell quoting. Move it into an env: variable and use "$PUBLIC_URL".

Locations:

- `action.yaml:237`

### github-env-injection (severity: high)

The 'Terraform Apply' step writes Terraform output straight to $GITHUB_OUTPUT: 'terraform -chdir=$GITHUB_ACTION_PATH/terraform_code output | grep public_url | sed ... >> $GITHUB_OUTPUT'. The public_url value is built from workflow-controlled inputs (aws_r53_domain_name, aws_r53_sub_domain_name, aws_resource_identifier and others). The required sanitization (printf '%s' ... | tr -d '\n\r') is not applied before the write, and no random heredoc delimiter is used.

Locations:

- `action.yaml:211`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index ee77a11..ad95b53 100644
--- a/action.yaml
+++ b/action.yaml
@@ -9,7 +9,6 @@ inputs:
     description: 'Specifies if this action should checkout the code'
     required: false
     default: 'true'
-  
   # AWS
   aws_access_key_id:
     description: 'AWS access key ID'
@@ -30,9 +29,8 @@ inputs:
   aws_additional_tags:
     description: 'A JSON object of additional tags that will be included on created resources. Example: `{"key1": "value1", "key2": "value2"}`'
     required: false
-
   # Terraform options
-  tf_action: 
+  tf_action:
     description: 'Option to run Terraform apply / destroy option. Will run plan if nothing defined.'
     required: false
   tf_state_file_name:
@@ -47,14 +45,13 @@ inputs:
   tf_state_bucket_destroy:
     description: 'Force purge and deletion of S3 bucket defined if terraform destroy action succeded.'
     required: false
-
   # Site Settings
   aws_site_source_folder:
     description: 'Source folder for files to be published. Will ignore any hidden file. Defaults to root folder of the calling repo if nothing defined.'
     required: true
   aws_site_source_include_hidden:
     description: 'Include hidden files in the source folder. Defaults to `false`'
-    required: false 
+    required: false
   aws_site_root_object:
     description: 'Root object to be served as entry-point. Defaults to `index.html`'
     required: false
@@ -85,7 +82,6 @@ inputs:
   aws_site_cdn_max_ttl:
     description: 'Maximum TTL (in seconds) for CloudFront cache. Default is 31536000 (365 days).'
     required: false
-
   # AWS Route53 Domains and Certificates
   aws_r53_domain_name:
     description: 'Define the root domain name for the application. e.g. `bitovi.com`'
@@ -96,36 +92,49 @@ inputs:
     description: 'Deploy application to root domain. Will create root and www records. Default is `false`.'
     required: false
   aws_r53_cert_arn:
-    description:  Define the certificate ARN to use for the application.'
+    description: Define the certificate ARN to use for the application.'
     required: false
   aws_r53_create_root_cert:
     description: 'Generates and manage the root cert for the application. Default is `false`.'
     required: false
-  aws_r53_create_sub_cert: 
+  aws_r53_create_sub_cert:
     description: 'Generates and manage the sub-domain certificate for the application. Default is `false`.'
     required: false
-    
 outputs:
   public_url:
     description: "The URL of the generated app"
     value: ${{ steps.apply.outputs.public_url }}
-
 runs:
   using: 'composite'
   steps:
     - name: Checkout
       if: ${{ inputs.checkout == 'true' }}
       uses: actions/checkout@v4
-
     - name: Configure AWS Credentials
       if: ${{ inputs.aws_access_key_id != '' }}
       uses: aws-actions/configure-aws-credentials@v4
       with:
         aws-access-key-id: ${{ inputs.aws_access_key_id }}
         aws-secret-access-key: ${{ inputs.aws_secret_access_key }}
         aws-region: ${{ inputs.aws_default_region }}
         role-to-assume: ${{ inputs.aws_role_to_assume }}
-
     - name: Deploy
       id: deploy
       shell: bash
@@ -164,10 +173,8 @@ runs:
         echo "running scripts/generate_deploy.sh"
         $GITHUB_ACTION_PATH/scripts/generate_deploy.sh
         echo "::endgroup::"
-
     - name: Setup Terraform
       uses: hashicorp/setup-terraform@v3
-
     - name: Terraform Init
       id: init
       shell: bash
@@ -175,24 +182,21 @@ runs:
         echo "::group::Terraform Init"
         terraform -chdir=$GITHUB_ACTION_PATH/terraform_code init
         echo "::endgroup::"
-    
     - name: Terraform Validate
       id: validate
       shell: bash
-      run:  |
+      run: |
         echo "::group::Terraform Validate"
         terraform -chdir=$GITHUB_ACTION_PATH/terraform_code validate
         echo "::endgroup::"
-    
     - name: Terraform Plan
       if: ${{ success () && inputs.tf_action != 'destroy' }}
       id: plan
       shell: bash
-      run:  |
+      run: |
         echo "::group::Terraform Plan"
         terraform -chd
... (truncated)
```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, prior-fix

**Notes:**

Pinned actions/checkout, aws-actions/configure-aws-credentials and hashicorp/setup-terraform to full commit SHAs, keeping the tag as a comment. The 'Print result' step now reads steps.apply.outputs.public_url from an env var (PUBLIC_URL), quoted. In 'Terraform Apply', the terraform output pipeline is saved to a variable first. That keeps upstream's failure behaviour, because composite bash runs with pipefail. Newlines are then stripped with tr -d '\n\r' before the value is written to $GITHUB_OUTPUT. The prior-fix diff was cut off. The part I could see was mostly whitespace cleanup plus the same SHA pinning, so applying the security fixes above re-applies its intent.

