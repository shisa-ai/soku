# Publish to PyPI

Pushing a `v*` tag starts [Publish to PyPI](https://github.com/shisa-ai/soku/actions/workflows/publish.yml).
Pushing `main` alone runs tests but does not publish. The workflow uses PyPI
Trusted Publishing and waits for deployment approval before uploading.

## One-time setup

Keep `shisa-de` on PyPI for existing installs. After renaming the GitHub
repository to `soku`, register a [pending publisher](https://pypi.org/manage/account/publishing/)
for the new distribution:

| Field | Value |
| --- | --- |
| Project | `shisa-soku` |
| GitHub owner | `shisa-ai` |
| Repository | `soku` |
| Workflow | `publish.yml` |
| Environment | `pypi-publish` |

The GitHub environment `pypi-publish` allows `v*` tags and requires approval
from `lhl`. Self-approval is enabled so the release author can approve the job.
The first successful upload creates the PyPI project.

## Release checklist

1. Check `git status -sb` and keep unrelated work out of the release.
2. Update both version fields: `pyproject.toml` and `soku/__init__.py`.
3. Add short release notes to `CHANGELOG.md`. Run `python -m pytest tests/`
   and review the README examples.
4. Commit the release files, run `git push origin main`, and wait for Tests to pass.
5. Tag the tested commit. Replace `0.7.0` throughout with the release version.

   ```bash
   git tag -a v0.7.0 -m "v0.7.0"
   git push origin v0.7.0
   ```

6. Open [Publish to PyPI](https://github.com/shisa-ai/soku/actions/workflows/publish.yml).
   The build checks version consistency, runs tests, builds and checks both
   distributions, and smoke-tests the installed wheel and tokenizer.
7. Once the build passes, review the run and approve the `pypi-publish` deployment.
8. Verify the published install:

   ```bash
   uvx --refresh --from 'shisa-soku==0.7.0' soku --help
   ```

9. Check that <https://pypi.org/project/shisa-soku/> shows the released version.
10. Create the GitHub release for the published tag:

   ```bash
   gh release create v0.7.0 --verify-tag --title "v0.7.0" --generate-notes
   ```

PyPI does not allow replacing uploaded distribution files. Release a new
version for fixes; do not move a published version tag.
