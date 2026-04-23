# Release runbook — `the13f-mcp`

**Audience:** the human or AI assistant cutting a version. Trimmed from
`the13f_2_0/RELEASE_RUNBOOK.md` for the single-package, monorepo-subfolder
case.

The package lives at `mcp_server/` in the `pickel-fintech/The13F` monorepo.
Tag pattern `sdk-mcp-vX.Y.Z` triggers a PyPI publish via GitLab CI once
the one-time bootstrap below is done.

---

## 0. One-time first-publish bootstrap

**Already done for `the13f-mcp`.** v0.1.1 shipped 2026-04-22 22:14 UTC. Skip
this section on subsequent releases; kept for the audit trail + in case we
ever need to rebuild the PyPI project from scratch.

Two first-release gotchas we hit and their fixes are documented below so the
next version doesn't repeat them:

1. `mcp_server/tests/test_smoke_against_flask.py` had an unguarded `import
   flask` which errored in CI where only `[dev]` deps install. Fixed in
   `cf69c9c` with `pytest.importorskip("flask")`. The smoke test is a
   monorepo integration check that should never have shipped in the PyPI
   package's CI scope — the importorskip keeps it in the source tree for
   local runs while skipping cleanly in CI.
2. PyPI Trusted Publisher's "Project name" must be GitLab's canonical
   lowercase slug (`the13f`), NOT the display-cased clone URL name (`The13F`).
   The JWT claim uses the lowercase form. Mismatch returns HTTP 422
   `invalid-publisher` on mint-token.

---

### 0.1 Create the PyPI project + Trusted Publisher

1. Go to <https://pypi.org/manage/account/publishing/>.
2. Add a new pending publisher for project `the13f-mcp`:
   - **Owner:** `pickelfintech`
   - **Repository:** `the13f`
   - **Workflow filename:** Not used on GitLab; put any placeholder.
   - **Environment name:** `publish-pypi-the13f-mcp` (CRITICAL — must
     differ from `publish-pypi-the13f` we will use for the Python SDK in
     v0.2.0, otherwise OIDC picks the wrong publisher and twine 403s).
3. Verify the environment name under CI job `sdk-mcp-publish` once
   `.gitlab-ci.yml` gains the publish jobs.

### 0.2 `.gitlab-ci.yml` — test + publish jobs

Production-proven pattern, ported from `sentisift-sdks/.gitlab-ci.yml` where
the same pipeline has successfully published `sentisift-mcp` multiple times:

- Two stages (`test`, `publish`). Publish `needs:` the test job so a broken
  test blocks the release.
- `interruptible: true` default so pushing a new commit cancels old pipelines
  automatically.
- Tag-version consistency gate — the job reads `version` from `pyproject.toml`
  and fails fast if it doesn't match the `sdk-mcp-vX.Y.Z` tag.
- OIDC mint-token call catches `HTTPError` and prints PyPI's response body
  to stderr so the failure reason is in the job log.
- `pip install build twine id` — the `id` package is what PyPI's OIDC flow
  expects.

Add (or merge into existing) `.gitlab-ci.yml` at the repo root:

```yaml
stages:
  - test
  - publish

default:
  interruptible: true

sdk-mcp-test:
  stage: test
  image: python:3.11-slim
  rules:
    - if: $CI_COMMIT_BRANCH
      changes:
        - mcp_server/**/*
        - .gitlab-ci.yml
    - if: $CI_COMMIT_TAG =~ /^sdk-mcp-v/
  before_script:
    - cd mcp_server
    - pip install --quiet -e ".[dev]"
  script:
    - pytest tests/ -v

sdk-mcp-publish:
  stage: publish
  image: python:3.11-slim
  rules:
    - if: $CI_COMMIT_TAG =~ /^sdk-mcp-v[0-9]+\.[0-9]+\.[0-9]+$/
  # PyPI Trusted Publishing requires environment="publish-pypi-the13f-mcp"
  # in the OIDC claim. Configured at pypi.org/manage/project/the13f-mcp/settings/publishing.
  # Future the13f Python SDK MUST use a DIFFERENT environment name so the
  # OIDC mint doesn't match the wrong project and cause 403 Forbidden.
  environment:
    name: publish-pypi-the13f-mcp
    url: https://pypi.org/project/the13f-mcp/
  id_tokens:
    PYPI_ID_TOKEN:
      aud: pypi
  needs: [sdk-mcp-test]
  before_script:
    - cd mcp_server
    - pip install --quiet build twine id
  script:
    - |
      SDK_VERSION=$(grep -oE 'version = "[^"]+"' pyproject.toml | head -1 | cut -d'"' -f2)
      TAG_VERSION="${CI_COMMIT_TAG#sdk-mcp-v}"
      if [ "$SDK_VERSION" != "$TAG_VERSION" ]; then
        echo "Version mismatch: tag=$TAG_VERSION, pyproject=$SDK_VERSION"
        exit 1
      fi
    - python -m build
    # Mint a short-lived PyPI API token from the GitLab JWT. Using Python's
    # urllib because the slim image has no curl. $PYPI_ID_TOKEN holds the JWT
    # value directly. On HTTP error we print PyPI's response body for
    # diagnostics (this is how the sentisift first-release 403 was debugged).
    - |
      PYPI_API_TOKEN=$(python - <<'PY'
      import json, os, sys, urllib.error, urllib.request
      req = urllib.request.Request(
          "https://pypi.org/_/oidc/mint-token",
          data=json.dumps({"token": os.environ["PYPI_ID_TOKEN"]}).encode(),
          headers={"Content-Type": "application/json"},
      )
      try:
          with urllib.request.urlopen(req) as resp:
              print(json.load(resp)["token"])
      except urllib.error.HTTPError as err:
          sys.stderr.write(f"OIDC mint-token failed: HTTP {err.code}\n")
          sys.stderr.write(err.read().decode("utf-8", errors="replace") + "\n")
          raise
      PY
      )
      twine upload --username __token__ --password "$PYPI_API_TOKEN" dist/*
```

### 0.3 Protect the tag pattern

GitLab → Settings → Repository → Protected Tags → add
`sdk-mcp-v*`, Allowed: Maintainers. Required so the masked CI variables
surface on tag-triggered jobs.

---

## 1. Standard release (per version)

### Step 1 — version bump

```
mcp_server/pyproject.toml             → version = "X.Y.Z"
mcp_server/src/the13f_mcp/_version.py → __version__ = "X.Y.Z"
mcp_server/CHANGELOG.md               → prepend a new entry
```

### Step 2 — sweep for stale version strings (MANDATORY)

```bash
cd "/Users/tomp/Dropbox/Pickel Fintech/projects/13f"
OLD=0.1.0; NEW=0.1.1
rg --no-heading -n "$OLD" mcp_server \
  --glob '!**/CHANGELOG.md' --glob '!**/dist/**' --glob '!**/*.egg-info/**'
```

For each hit: update to `$NEW`, replace with a placeholder, or leave (if
historical). Then re-grep for `$NEW` to catch hardcoded references that
shouldn't be there.

### Step 3 — local validation

```bash
cd mcp_server
rm -rf dist build
python3 -m build --sdist --wheel
python3 -m twine check dist/*
python3 -m pytest tests -v
```

### Step 4 — smoke test against production

```bash
rm -rf /tmp/the13f-mcp-smoke
python3 -m venv /tmp/the13f-mcp-smoke
/tmp/the13f-mcp-smoke/bin/pip install "mcp_server/"
THE13F_API_KEY=pf13f_... /tmp/the13f-mcp-smoke/bin/python3 -c "
from the13f_mcp import tools
print('quarters:', tools.list_quarters())
print('regime:', tools.get_market_regime(quarter='q4y2025'))
"
```

If either call crashes with a validation error or returns an unexpected
shape, the MCP models are out of sync with the live API. Fix before
tagging.

### Step 5 — commit

Stage only the release files:

```bash
cd /Users/tomp/Dropbox/Pickel Fintech/projects/13f
git add \
  mcp_server/pyproject.toml \
  mcp_server/src/the13f_mcp/_version.py \
  mcp_server/CHANGELOG.md \
  mcp_server/README.md
git commit -m "release: the13f-mcp vX.Y.Z — <one-line summary>"
git push origin main
```

### Step 6 — tag

```bash
git tag -a sdk-mcp-vX.Y.Z -m "the13f-mcp vX.Y.Z — <summary>"
git push origin sdk-mcp-vX.Y.Z
```

### Step 7 — watch CI

Tell Tom to refresh
<https://gitlab.com/pickel-fintech/The13F/-/pipelines> and paste the
last 30 lines of the `sdk-mcp-publish` job if it fails. Common
first-release pitfalls inherited from `the13f_2_0/RELEASE_RUNBOOK.md`:

| Symptom | Fix |
|---|---|
| `cat: [MASKED]: File name too long` | Mint OIDC token via Python urllib, not shell file paths. |
| `curl: command not found` | Use Python urllib (slim image has no curl). |
| `403 Forbidden` from `upload.pypi.org` | Environment-name mismatch. Verify §0.1 step 3. |

### Step 8 — verify registry

```bash
curl -s https://pypi.org/pypi/the13f-mcp/json | python3 -c "
import json, sys
d = json.load(sys.stdin)
print('Latest:', d['info']['version'])"
```

### Step 9 — post-release smoke test

Install the published package from a fresh venv and repeat Step 4 with
`pip install the13f-mcp==X.Y.Z` instead of the local path.

---

## 2. Release request template

Tom pastes this when asking for a release:

```
Release request:
- What changed: <summary>
- Version: 0.X.Y
- API key for smoke test: pf13f_...
- Yank previous: no
```

---

## 3. Yanking a broken release

Web UI only:
<https://pypi.org/manage/project/the13f-mcp/release/X.Y.Z/> → scroll to
"Yank release" → one-line reason → Yank.

Yanking does NOT delete the version; it prevents `pip install the13f-mcp`
(without a pin) from picking it. Existing pinned installs still work.
