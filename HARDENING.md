<!-- markdownlint-disable -->

# Hardening Report: devops-infra--action-tflint/v1.0.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--action-tflint/v1.0.5** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag rather than a SHA digest: `image: docker://devopsinfra/action-tflint:v1.0.5`. Pin it to an immutable digest, e.g. `docker://devopsinfra/action-tflint@sha256:<digest> # v1.0.5`.

Locations:

- `action.yml:27`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index d4ce929..5f586c0 100644
--- a/action.yml
+++ b/action.yml
@@ -24,7 +24,7 @@ inputs:
     default: "true"
 runs:
   using: docker
-  image: docker://devopsinfra/action-tflint:v1.0.5
+  image: docker://devopsinfra/action-tflint@sha256:69996f95f392376079a091f004a4cf380201ce2117a35e1f7a6cb86519c9f898 # v1.0.5
 branding:
   color: purple
   icon: upload-cloud

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://devopsinfra/action-tflint:v1.0.5@sha256:69996f95f392376079a091f004a4cf380201ce2117a35e1f7a6cb86519c9f898. Looked up the digest, and it matches the previous harden. Kept the docker:// scheme and the tag inline.

