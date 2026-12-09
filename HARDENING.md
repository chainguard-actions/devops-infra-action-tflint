<!-- markdownlint-disable -->

# Hardening Report: devops-infra--action-tflint/v1.0.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--action-tflint/v1.0.3** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action image is referenced by a mutable tag instead of a SHA256 digest: `image: docker://devopsinfra/action-tflint:v1.0.3`. Pin it to `devopsinfra/action-tflint@sha256:<digest> # v1.0.3`.

Locations:

- `action.yml:27`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 626c100..b3ef9b8 100644
--- a/action.yml
+++ b/action.yml
@@ -24,7 +24,7 @@ inputs:
     default: "true"
 runs:
   using: docker
-  image: docker://devopsinfra/action-tflint:v1.0.3
+  image: docker://devopsinfra/action-tflint@sha256:6ff7a17eefe1dc74d8b8ac8dd8d9a7632debaa119d1c1df5468a78fe02a0d473 # v1.0.3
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

Pinned runs.image to docker://devopsinfra/action-tflint:v1.0.3@sha256:6ff7a17eefe1dc74d8b8ac8dd8d9a7632debaa119d1c1df5468a78fe02a0d473 (digest resolved via registry, matches prior harden), keeping docker:// scheme and inline tag.

