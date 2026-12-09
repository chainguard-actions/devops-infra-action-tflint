<!-- markdownlint-disable -->

# Hardening Report: devops-infra--action-tflint/v1.0.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--action-tflint/v1.0.4** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a mutable tag where it should use a SHA digest: `image: docker://devopsinfra/action-tflint:v1.0.4`. Whoever controls that tag can change the image the action runs. Pin it to an @sha256 digest instead.

Locations:

- `action.yml:27`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 8ab6a47..f628409 100644
--- a/action.yml
+++ b/action.yml
@@ -24,7 +24,7 @@ inputs:
     default: "true"
 runs:
   using: docker
-  image: docker://devopsinfra/action-tflint:v1.0.4
+  image: docker://devopsinfra/action-tflint@sha256:574c9e5302ba10759173e3b9f997b2201621528ec5c55cca2cce2847965881d1 # v1.0.4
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

Pinned runs.image to docker://devopsinfra/action-tflint:v1.0.4@sha256:574c9e5302ba10759173e3b9f997b2201621528ec5c55cca2cce2847965881d1 (digest from registry lookup, same as prior harden). docker:// scheme kept and tag kept inline.

