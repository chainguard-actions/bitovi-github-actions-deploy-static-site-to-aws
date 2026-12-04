<!-- markdownlint-disable -->

# Hardening Report: bitovi--github-actions-deploy-static-site-to-aws/v0.2.9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **bitovi--github-actions-deploy-static-site-to-aws/v0.2.9** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite action references actions by mutable tags instead of 40-character commit SHAs: `uses: actions/checkout@v4`, `uses: aws-actions/configure-aws-credentials@v4`, `uses: hashicorp/setup-terraform@v3`.

Locations:

- `action.yaml:118`
- `action.yaml:122`
- `action.yaml:169`

### script-injection (severity: high)

Rule (a) violated: in the 'Print result' step, a GitHub expression is placed directly inside the run: script: `echo ${{ steps.apply.outputs.public_url }} >> $GITHUB_STEP_SUMMARY`. The value comes from Terraform output, which is built from workflow inputs (domain and sub-domain names). Pass it through an env: variable and expand it double-quoted instead.

Locations:

- `action.yaml:230`

### github-env-injection (severity: high)

In the 'Terraform Apply' step, `terraform ... output | grep public_url | sed ... >> $GITHUB_OUTPUT` writes a value built from workflow-controlled inputs (aws_r53_domain_name, aws_r53_sub_domain_name, bucket names) to $GITHUB_OUTPUT. No `printf '%s' ... | tr -d '\n\r'` sanitization runs before the write, and no random heredoc delimiter is used.

Locations:

- `action.yaml:204`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index ee77a11..d933acd 100644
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

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed scripts/generate_deploy.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/scripts/generate_deploy.sh b/scripts/generate_deploy.sh
index 522faca..cf9b6dc 100755
--- a/scripts/generate_deploy.sh
+++ b/scripts/generate_deploy.sh
@@ -87,29 +87,29 @@ else
   fi
 fi
 
-aws_tf_state_bucket=$(generate_var aws_tf_state_bucket $TF_STATE_BUCKET)
+aws_tf_state_bucket=$(generate_var aws_tf_state_bucket "$TF_STATE_BUCKET")
 #-- AWS Specific --#
-aws_additional_tags=$(generate_var aws_additional_tags $AWS_ADDITIONAL_TAGS)
-aws_default_region=$(generate_var aws_default_region $AWS_DEFAULT_REGION)
-#aws_site_source_folder=$(generate_var aws_site_source_folder $AWS_SITE_SOURCE_FOLDER)
+aws_additional_tags=$(generate_var aws_additional_tags "$AWS_ADDITIONAL_TAGS")
+aws_default_region=$(generate_var aws_default_region "$AWS_DEFAULT_REGION")
+#aws_site_source_folder=$(generate_var aws_site_source_folder "$AWS_SITE_SOURCE_FOLDER")
 aws_site_source_folder="aws_site_source_folder = \"${SOURCE_FILES}\""
-aws_site_bucket_name=$(generate_var aws_site_bucket_name $AWS_SITE_BUCKET_NAME)
-aws_site_cdn_enabled=$(generate_var aws_site_cdn_enabled $AWS_SITE_CDN_ENABLED)
-aws_site_cdn_aliases=$(generate_var aws_site_cdn_aliases $AWS_SITE_CDN_ALIASES)
-aws_site_cdn_custom_error_codes=$(generate_var aws_site_cdn_custom_error_codes $AWS_SITE_CDN_CUSTOM_ERROR_CODES)
-aws_site_cdn_response_headers_policy_id=$(generate_var aws_site_cdn_response_headers_policy_id $AWS_SITE_CDN_RESPONSE_HEADERS_POLICY_ID)
-aws_site_cdn_min_ttl=$(generate_var aws_site_cdn_min_ttl $AWS_SITE_CDN_MIN_TTL)
-aws_site_cdn_default_ttl=$(generate_var aws_site_cdn_default_ttl $AWS_SITE_CDN_DEFAULT_TTL)
-aws_site_cdn_max_ttl=$(generate_var aws_site_cdn_max_ttl $AWS_SITE_CDN_MAX_TTL)
-aws_site_root_object=$(generate_var aws_site_root_object $AWS_SITE_ROOT_OBJECT)
-aws_site_error_document=$(generate_var aws_site_error_document $AWS_SITE_ERROR_DOCUMENT)
-aws_r53_domain_name=$(generate_var aws_r53_domain_name $AWS_R53_DOMAIN_NAME)
-aws_r53_root_domain_deploy=$(generate_var aws_r53_root_domain_deploy $AWS_R53_ROOT_DOMAIN_DEPLOY)
-#aws_r53_enable_cert=$(generate_var aws_r53_enable_cert $AWS_R53_ENABLE_CERT)
-aws_r53_enable_cert=$(generate_var aws_r53_enable_cert $AWS_SITE_CDN_ENABLED) # Intentional. Only true if CDN is enabled. 
-aws_r53_cert_arn=$(generate_var aws_r53_cert_arn $AWS_R53_CERT_ARN)
-aws_r53_create_root_cert=$(generate_var aws_r53_create_root_cert $AWS_R53_CREATE_ROOT_CERT)
-aws_r53_create_sub_cert=$(generate_var aws_r53_create_sub_cert $AWS_R53_CREATE_SUB_CERT)
+aws_site_bucket_name=$(generate_var aws_site_bucket_name "$AWS_SITE_BUCKET_NAME")
+aws_site_cdn_enabled=$(generate_var aws_site_cdn_enabled "$AWS_SITE_CDN_ENABLED")
+aws_site_cdn_aliases=$(generate_var aws_site_cdn_aliases "$AWS_SITE_CDN_ALIASES")
+aws_site_cdn_custom_error_codes=$(generate_var aws_site_cdn_custom_error_codes "$AWS_SITE_CDN_CUSTOM_ERROR_CODES")
+aws_site_cdn_response_headers_policy_id=$(generate_var aws_site_cdn_response_headers_policy_id "$AWS_SITE_CDN_RESPONSE_HEADERS_POLICY_ID")
+aws_site_cdn_min_ttl=$(generate_var aws_site_cdn_min_ttl "$AWS_SITE_CDN_MIN_TTL")
+aws_site_cdn_default_ttl=$(generate_var aws_site_cdn_default_ttl "$AWS_SITE_CDN_DEFAULT_TTL")
+aws_site_cdn_max_ttl=$(generate_var aws_site_cdn_max_ttl "$AWS_SITE_CDN_MAX_TTL")
+aws_site_root_object=$(generate_var aws_site_root_object "$AWS_SITE_ROOT_OBJECT")
+aws_site_error_document=$(generate_var aws_site_error_document "$AWS_SITE_ERROR_DOCUMENT")
+aws_r53_domain_name=$(generate_var aws_r53_domain_name "$AWS_R53_DOMAIN_NAME")
+aws_r53_root_domain_deploy=$(generate_var aws_r53_root_domain_deploy "$AWS_R53_ROOT_DOMAIN_DEPLOY")
+#aws_r53_enable_cert=$(generate_var aws_r53_enable_cert "$AWS_R53_ENABLE_CERT")
+aws_r53_enable_cert=$(generate_var aws_r53_enable_cert "$AWS_SITE_CDN_ENABLED") # Intentional. Only true if CDN is enabled. 
+aws_r53_cert_arn=$(generate_var aws_r53_cert_arn "$AWS_R53_CERT_ARN")
+aws_r53_create_root_cert=$(generate_var aws_r53_create_root_cert "$AWS_R53_CREATE_ROOT_CERT")
+aws_r53_create_sub_cert=$(generate_var aws_r53_create_sub_cert "$AWS_R53_CREATE_SUB_CERT")
 
 # ------------------
... (truncated)
```

Locations:

- `scripts/generate_deploy.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, prior-fix

**Notes:**

Pinned three actions to commit SHAs: actions/checkout v4 (11d5960a…), aws-actions/configure-aws-credentials v4 (7474bc46…) and hashicorp/setup-terraform v3 (b9cd54a3…). Each keeps its tag in a trailing comment.

script-injection: the 'Print result' step now gets steps.apply.outputs.public_url through env as PUBLIC_URL and writes it with echo "$PUBLIC_URL".

github-env-injection: 'Terraform Apply' now saves the result of the terraform output | grep | sed pipeline to a variable first. It then removes newlines with printf '%s' | tr -d '\n\r' and writes it to "$GITHUB_OUTPUT". Terraform defines only one public_url output, so stripping newlines doesn't merge any lines. The step still fails under the composite shell's errexit and pipefail when the pipeline fails, just as before.

prior-fix: put the previous harden's quoting back in scripts/generate_deploy.sh. Every generate_var call now passes "$VAR" in double quotes, and the check_bucket_name.sh argument is quoted too. The earlier action.yaml patch shown in the finding was mostly whitespace cleanup. Its security change was the SHA pinning, which is now in place.

One mistake to clean up: I accidentally created an empty file, hardened/action/scripts/generate_deploy.sh.tmp. Nothing references it and it does nothing, but there was no delete tool, so it needs to be removed by hand before publishing.

