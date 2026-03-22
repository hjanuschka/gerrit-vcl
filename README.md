# git-vcl: Virtual CLs for Gerrit

Split a single commit into multiple chained Gerrit CLs for review, while keeping one commit for development.

## The Problem

Reviewers want small, focused CLs. Developers want to work on a single commit. Maintaining multiple dependent CLs means:

- **Rebase hell** -- changing CL 1 of 5 requires rebasing CLs 2-5
- **Contradicting feedback** -- different reviewers on different CLs give conflicting direction
- **Context switching** -- tracking review state across 10 CLs is exhausting
- **Lost momentum** -- async review across many CLs stalls progress for weeks

## The Solution

Define a `.virtual-cls.json` that maps files to virtual CLs. `git vcl push` splits your single commit into a chain of Gerrit CLs automatically. Amend your commit and push again -- existing CLs get updated.

```
Your single commit (18 files)
        |
        | git vcl push
        v
CL 1: entity-layer    (3 files)  \
CL 2: proto-cache     (4 files)   |-- relation chain in Gerrit
CL 3: rest-api        (5 files)   |
CL 4: frontend        (6 files)  /
```

CLs appear as a **relation chain** in Gerrit, each reviewable independently.

## Install

```bash
# Clone and symlink
git clone https://github.com/hjanuschka/gerrit-vcl.git
ln -s $(pwd)/gerrit-vcl/git-vcl /usr/local/bin/git-vcl

# Requires jq
brew install jq   # macOS
apt install jq    # Linux
```

## Workflows

### A) Single commit, split for review

You have one commit with all your changes. Split it into focused CLs:

```bash
# 1. Make your changes in a single commit
git commit -m "Add avatar email option"

# 2. Generate the spec file
git vcl init

# 3. Edit .virtual-cls.json to split files into virtual CLs
vim .virtual-cls.json

# 4. Validate all files are assigned
git vcl validate

# 5. Push -- creates chained CLs on Gerrit
git vcl push

# 6. Address review feedback, amend your commit
vim some-file.java
git add -u && git commit --amend

# 7. Push again -- updates existing CLs (same Change-Ids)
git vcl push
```

### B) Existing stacked branches

You already have stacked branches (`cl1 -> cl2 -> cl3`). Import them:

```bash
# 1. Import branch structure into .virtual-cls.json
git vcl import feature/entity feature/rest-api feature/frontend

# 2. Squash into a single commit for the vcl workflow
git vcl squash

# 3. Push -- splits back into chained CLs, preserving Change-Ids
git vcl push

# 4. Now work on a single commit going forward
vim some-file.java
git add -u && git commit --amend
git vcl push
```

`import` diffs each branch against its predecessor, extracts Change-Ids from commit messages, and builds the spec automatically.

## Commands

| Command | Description |
|---------|-------------|
| `git vcl init` | Generate `.virtual-cls.json` from current commit's changed files |
| `git vcl import <branches...>` | Generate `.virtual-cls.json` from existing stacked branches |
| `git vcl squash` | Squash stacked branches into a single commit |
| `git vcl validate` | Check that all changed files are assigned to exactly one virtual CL |
| `git vcl push` | Split commit into chained CLs and push to Gerrit |
| `git vcl push --dry-run` | Show what would be pushed without pushing |
| `git vcl log` | Show virtual CL structure with CL links |
| `git vcl status` | Query Gerrit for review status of each virtual CL |

## `.virtual-cls.json` Format

Minimal -- just `id`, `title`, and `files`:

```json
{
  "version": 1,
  "base_change_id": "I045c...",
  "virtual_cls": [
    {
      "id": "entity-layer",
      "title": "Add avatarEmail field to Account entity",
      "files": [
        "java/com/google/gerrit/entities/Account.java",
        "java/com/google/gerrit/server/account/AccountDelta.java"
      ]
    },
    {
      "id": "rest-api",
      "title": "Add REST endpoint for avatar email",
      "depends_on": ["entity-layer"],
      "files": [
        "java/com/google/gerrit/server/restapi/account/PutAvatarEmail.java"
      ]
    }
  ]
}
```

Add reviewers via the Gerrit web UI, or optionally in the JSON.

After first push, CL numbers and URLs are saved back into the JSON automatically:

```json
{
  "id": "entity-layer",
  "title": "Add avatarEmail field to Account entity",
  "files": ["..."],
  "change_id": "I5930cfcf36731c717c4664e44feca97d2226db80",
  "cl_number": 554881,
  "cl_url": "https://gerrit-review.googlesource.com/c/gerrit/+/554881"
}
```

### Fields

| Field | Required | Description |
|-------|----------|-------------|
| `base_change_id` | yes | Change-Id from your commit. Used to generate stable Change-Ids for virtual CLs. |
| `upstream` | no | Branch to diff against (default: `origin/master`) |
| `target_branch` | no | Gerrit target branch (default: `master`) |
| `remote_url` | no | Override push URL |
| `virtual_cls[].id` | yes | Unique identifier for the virtual CL |
| `virtual_cls[].title` | yes | Commit subject line |
| `virtual_cls[].files` | yes | Files belonging to this virtual CL |
| `virtual_cls[].description` | no | Commit body |
| `virtual_cls[].reviewers` | no | Gerrit reviewers to add on push |
| `virtual_cls[].depends_on` | no | IDs of virtual CLs this depends on (controls commit order) |
| `virtual_cls[].change_id` | auto | Set after first push or import |
| `virtual_cls[].cl_number` | auto | Set after first push |
| `virtual_cls[].cl_url` | auto | Set after first push |

## How It Works

`git vcl push` does this behind the scenes:

1. Stashes any uncommitted changes (untracked files, WIP edits -- doesn't matter)
2. Creates a temporary branch from the merge-base with upstream
3. For each virtual CL (in dependency order):
   - Checks out only its files from your commit
   - Creates a commit with a deterministic Change-Id
4. Pushes the commit chain to `refs/for/<target_branch>`
5. Returns to your original branch and restores stashed changes
6. Saves CL numbers and URLs back into `.virtual-cls.json`

The resulting commit chain:

```
origin/master
  +-- commit 1 (entity-layer)     Change-Id: Iaaa...
  +-- commit 2 (proto-cache)      Change-Id: Ibbb...
  +-- commit 3 (rest-api)         Change-Id: Iccc...
  +-- commit 4 (frontend)         Change-Id: Iddd...  <-- pushed to refs/for/master
```

Gerrit shows these as a **relation chain**. Each CL is independently reviewable. Re-pushing after amending updates existing CLs (same Change-Ids).

## Example

See [examples/avatar-email](examples/avatar-email/) for a real-world `.virtual-cls.json` that splits an 18-file Gerrit CL into 4 focused virtual CLs.

## Limitations

- **File-level only**: Files are assigned to virtual CLs entirely. No hunk-level splitting.
- **Linear chain**: Virtual CLs form a linear commit chain. Diamond dependencies are flattened.
- **Gerrit only**: Uses Gerrit's `refs/for/` push model. Not compatible with GitHub PRs.

## License

MIT
