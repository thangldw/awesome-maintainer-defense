# Distribution

Version `1.2.0` is distributed through one source repository, one PyPI project, GitHub release artifacts, and the existing ChatGPT/Codex plugin listing. A channel is verified only after its public artifact is fetched and checked.

## Release artifacts

- `maintainer-defense-kit.py` and its SHA-256 file.
- Compatibility standalone `maintainer-defense.py` and its SHA-256 file.
- Python wheel and source distribution for `maintainer-defense-kit`.
- Deterministic `awesome-maintainer-defense-openai-skills-v1.2.0.zip`.
- `SHA256SUMS.txt` covering every public release asset.

The tag, package metadata, CLI version, plugin manifests, formula URL/checksum, artifact names, and release title must all resolve to `1.2.0` before tagging.

## Publication controls

There is no hosted release workflow (removed on 2026-12-18); releases are built and published from a local checkout with full history. Before tagging, run `make test validate pilot-verify package distribution-test`. Publish the GitHub release with `gh release create <tag> --verify-tag` and the built assets, and upload to PyPI with `twine upload --skip-existing dist/*` so a partial run can be resumed without overwriting package files.

The OpenAI bundle updates the existing listing [`plugins_6a6edab2886c81918be9c9772e4ca904`](https://chatgpt.com/plugins/plugins_6a6edab2886c81918be9c9772e4ca904). Release automation must not create another listing or modify unrelated plugins. Listing metadata, Security category, support URL, skill content, prompts, scan result, attestations, review approval, and final public version are verified separately in OpenAI Platform.

## Consumer verification

Download `SHA256SUMS.txt` and verify the required artifact before execution. For PyPI, pin `maintainer-defense-kit==1.2.0` in an isolated environment and confirm `maintainer-defense --version`. For the plugin, confirm the public directory displays `1.2.0` and the expected skill before treating publication as complete.

## Recovery

If build or verification fails, do not publish the tag. If GitHub succeeds but PyPI fails, rerun the PyPI upload for the same tag after fixing channel configuration; existing files remain unchanged and missing artifacts publish. If PyPI succeeds but GitHub fails, upload the exact already-built assets for the same signed/verified tag. If plugin review fails, keep the existing public version and revise only the draft update on the existing listing.

Never reuse a version for different bytes. A changed artifact requires a new version.
