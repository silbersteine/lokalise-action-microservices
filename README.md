# Lokalise GitHub Actions — multi-MFE setup

Demo repository showing how multiple micro-frontends (MFEs) can sync translation files with a **single shared Lokalise project** using the official [lokalise-push-action](https://github.com/lokalise/lokalise-push-action) and [lokalise-pull-action](https://github.com/lokalise/lokalise-pull-action).

Each MFE repo pushes its base-language files to Lokalise and pulls translations back as a GitHub PR. Keys are scoped per repo with **tags** (always) and, in this demo, with a **repo-name filename prefix** (optional depending on your key strategy — see below).

## Layout

```
public/locales/
└── en/
    └── file.json          # base language (uploaded to Lokalise)
.github/workflows/
├── push.yml               # upload base language → Lokalise
└── pull.yml               # download translations → PR
```

Target languages appear under `public/locales/<lang>/` after a successful pull.

## Setup

1. Create (or reuse) a Lokalise **Web and mobile** project.
2. In each MFE GitHub repo, configure:
   - **Secret** `LOKALISE_API_TOKEN` — Lokalise API token with upload/download rights
   - **Variable** `LOKALISE_PROJECT_ID` — same project ID for every MFE that should share that Lokalise project
3. Ensure Actions can create PRs: **Settings → Actions → General → Workflow permissions** → Read and write, and allow GitHub Actions to create/approve PRs.
4. Copy or adapt `.github/workflows/push.yml` and `pull.yml`, then run **Auto Push Lokalise** / **Auto Pull translations from Lokalise** from the Actions tab.

Official docs: [GitHub Actions for content exchange](https://developers.lokalise.com/docs/github-actions).

---

## Mapping repos to one Lokalise project

### Tags (always recommended)

On push, keys are tagged with the GitHub **repository name** (and optionally the branch). On pull, `include_tags` filters to that repo’s keys only.

That is enough for accurate repo ↔ Lokalise mapping **when every key name is already unique across all MFEs and files** — for example if you use stable namespaces in key names:

```json
{
  "checkout.cart.title": "Your cart",
  "checkout.cart.checkout_button": "Checkout"
}
```

vs another MFE:

```json
{
  "profile.settings.title": "Settings",
  "profile.settings.save_button": "Save"
}
```

In that model you can drop the custom filename-prefix staging / post-process steps and keep only repo tags for scoping.

### Repo filename prefix (this demo)

Lokalise treats keys with the same name as the same key **unless** they are distinguished by filename (`distinguish_by_file`, enabled by the push action by default).

If two MFEs both ship paths like `public/locales/en/file.json` and reuse plain key names (`welcome_message`, `submit_button`, …), uploads collide in the shared project.

This demo therefore prefixes Lokalise filenames with the GitHub repo name:

| In the Git repo | Filename stored in Lokalise |
| --- | --- |
| `public/locales/en/file.json` | `{repo-name}/public/locales/%LANG_ISO%/file.json` |

**Use the filename prefix when:**

- Key names are **not** uniquely namespaced across MFEs, **and**
- Translation file paths are the **same** (or would otherwise collide) across MFEs

**Skip the filename prefix when:**

- Key names are unique across files and MFEs (namespaces or equivalent), **and**
- Repo **tags** alone are enough to filter each MFE’s keys on pull

---

## Push workflow (`.github/workflows/push.yml`)

### Custom: stage under repo prefix

The Upload API’s `filename` is taken from the **path on disk**. There is no separate “Lokalise-only filename” override that still reads the real local file (overriding `filename` in `additional_params` breaks the local read).

So before calling the push action we copy translations under a folder named after the repo:

```yaml
- name: Stage translations under repo prefix
  run: |
    REPO="${{ github.event.repository.name }}"
    mkdir -p "$REPO"
    cp -a public "$REPO/"
```

Then `translations_path` points at the staged tree:

```yaml
translations_path: |
  ${{ github.event.repository.name }}/public/locales
```

With `include_path: true` (push action default), Lokalise stores the prefixed path as the filename. The staging directory is ephemeral on the runner and is never committed.

### Tags

```yaml
"tags": ["${{ github.event.repository.name }}", "${{ github.ref_name }}"]
```

Repo tag scopes keys to this MFE; branch tag is optional extra context.

### Other notes

- `rambo_mode: true` uploads all base-language files (useful for demos / full sync). For incremental CI, prefer change detection / `use_tag_tracking` instead.
- `cleanup_mode: true` removes keys **missing from this upload for that file**. Preferentially use with prefixed filenames so other MFEs’ files are not cleaned up by mistake.

---

## Pull workflow (`.github/workflows/pull.yml`)

### Filter by repo

```yaml
skip_include_tags: true
additional_params: >
  {
    "include_tags": ["${{ github.event.repository.name }}"]
  }
```

`skip_include_tags: true` disables the action’s default branch-name tag filter so your repo tag controls what is downloaded.

### Custom: dual `translations_path` + strip prefix

Lokalise still exports original (prefixed) filenames, so the zip unpacks as:

```text
{repo-name}/public/locales/<lang>/file.json
```

The repo on disk expects:

```text
public/locales/<lang>/file.json
```

This workflow:

1. Lists **both** paths in `translations_path` so change detection sees the downloaded prefixed files.
2. Runs `post_process_command` to copy `{repo}/public/` → `public/` and delete the temporary `{repo}` folder **before** the PR is committed.
3. Requires **pull action v5+**, which stages only paths that still have git changes after post-process. On v4.5.0, `git add` still targets every `translations_path` glob and fails after the prefixed folder is removed.

If you are **not** using filename prefixes (unique key namespaces + tags only), use a single `translations_path: public/locales`, drop the post-process step, and keep `include_tags` with the repo name.

---

## Multi-MFE checklist

| Concern | Approach in this demo |
| --- | --- |
| Same Lokalise project | Same `LOKALISE_PROJECT_ID` in every MFE |
| Isolate each MFE’s keys on pull | Tag with `github.event.repository.name` |
| Avoid key collisions when paths/key names overlap | Prefix Lokalise filenames with repo name (staging on push, strip on pull) |
| Unique namespaced keys already | Tags only — remove staging / dual path / post-process |

To validate end-to-end, duplicate this repo (e.g. `…-duplicate`), point both at the same Lokalise project, push from each, and confirm filenames/tags stay separated in Lokalise and that each pull PR only updates that repo’s files.

## References

- [Lokalise GitHub Actions docs](https://developers.lokalise.com/docs/github-actions)
- [lokalise-push-action](https://github.com/lokalise/lokalise-push-action)
- [lokalise-pull-action](https://github.com/lokalise/lokalise-pull-action)
- [Upload a file API](https://developers.lokalise.com/reference/upload-a-file)
- [Download files API](https://developers.lokalise.com/reference/download-files)
