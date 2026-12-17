# Publish to PyPI

Releases use GitHub Actions and PyPI Trusted Publishing. No PyPI API token is
stored in GitHub.

## One-time setup

**Release blocked:** [PyPI’s `soku` project](https://pypi.org/project/soku/)
belongs to another publisher. Do not tag a release until Shisa controls the
project or chooses a different distribution name. If the name changes, update
`pyproject.toml`, the artifact patterns and project URL in `publish.yml`, and
the install and verification commands. The import and CLI can remain `soku`.

After the GitHub rename, configure Trusted Publishing on the project you
control. For a new project, register a [pending publisher](https://pypi.org/manage/account/publishing/)
using the chosen distribution name in place of `soku` in the Project field:

| Field | Value |
| --- | --- |
| Project | `soku` |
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
4. Commit the release files, then push the commit and an annotated tag:

   ```bash
   git push origin main
   git tag -a v0.1.0 -m "v0.1.0"
   git push origin v0.1.0
   ```

   Replace `0.1.0` with the version being released.

5. Create the GitHub release for the tag:

   ```bash
   gh release create v0.1.0 --title "v0.1.0" --generate-notes
   ```

6. Open [Publish to PyPI](https://github.com/shisa-ai/soku/actions/workflows/publish.yml).
   The build checks version consistency, runs tests, builds and checks both
   distributions, and smoke-tests the installed wheel and tokenizer.
7. Once the build passes, review the run and approve the `pypi-publish` deployment.
8. Verify the published install:

   ```bash
   uvx --refresh --from 'soku==0.1.0' soku --help
   ```

9. Check that <https://pypi.org/project/soku/> shows the released version.
   Check that <https://github.com/shisa-ai/soku/releases> shows the
   corresponding GitHub release.

PyPI does not allow replacing uploaded distribution files. Release a new
version for fixes; do not move a published version tag.
