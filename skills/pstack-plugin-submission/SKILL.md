---
name: pstack-plugin-submission
description: "Use when preparing or auditing an OpenClaw plugin package for a ClawHub submission, including manifest, provenance, installed behavior and publication preview."
user-invocable: true
disable-model-invocation: true
---

# OpenClaw Plugin Submission

Resolve the existing source repository, owning publisher, package scope and supported OpenClaw version. Start from the current package when one exists. For a new package, choose the smallest native shape that meets the requirement. A skill bundle needs a supported bundle marker and metadata. A code plugin needs the owning SDK, a distinct manifest ID and valid build and runtime entries. Use the version-matched [OpenClaw plugin documentation](https://docs.openclaw.ai/plugins/sdk-setup) and [ClawHub publishing rules](https://docs.openclaw.ai/clawhub/publishing).

1. Check the package purpose against its declared capabilities and actual files. Review manifest identity, version, host compatibility, license and provenance, and any file, network, configuration or persistence effects. Keep authoring receipts and private fixtures outside the release artifact. Verify that all declared runtime entries and references ship.
2. Run `clawhub package validate` with the available validator and the selected target when its CLI supports it. Confirm the available flags with the installed help. Investigate each finding at its source and revalidate after fixing it.
3. Install the proposed artifact in an isolated OpenClaw profile with the stated host version. Check discovery, activation and package boundaries. If it extends another plugin, install the exact base release as well and verify coexistence. Exercise at least the changed entry point where an authorized fixture exists.
4. Run `clawhub package publish` with `--dry-run` and inspect the proposed artifact, owner, name, version and file list. The dry-run is preparation. For an explicitly authorized publication, use the publisher's supported route and verify release visibility and scanner status separately.

Return the package identity, exact checked revision or artifact digest, validation result, runtime evidence and approval or publication status.
