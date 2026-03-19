# git-vcl: Virtual CLs for Gerrit

Split a single commit into multiple chained Gerrit CLs for review, while keeping one commit for development.

## The Problem

Reviewers want small, focused CLs. Developers want to work on a single commit. Maintaining multiple dependent CLs means:

- **Rebase hell** - changing CL 1 of 5 requires rebasing CLs 2-5
- **Contradicting feedback** - different reviewers on different CLs give conflicting direction
- **Context switching** - tracking review state across 10 CLs is exhausting
- **Lost momentum** - async review across many CLs stalls progress for weeks

## The Solution

Define a `.virtual-cls.json` that maps files to virtual CLs. `git vcl push` splits your single commit into a chain of Gerrit CLs automatically. Amend your commit and push again -- existing CLs get updated.

```
Your single commit (18 files)
        |
        | git vcl push
        v
CL 1: entity-layer    (3 files)  --> reviewer: nitzan
CL 2: proto-cache      (4 files)  --> reviewer: nitzan
CL 3: rest-api         (5 files)  --> reviewer: nasser
CL 4: frontend         (6 files)  --> reviewer: milutin
```

CLs appear as a **relation chain** in Gerrit, each reviewable independently.

## Install

```bash
# Clone and add to PATH
git clone https://github.com/hjanuschka/gerrit-vcl.git
ln -s $(pwd)/gerrit-vcl/git-vcl /usr/local/bin/git-vcl

# Requires jq
brew install jq   # macOS
apt install jq    # Linux
```

## Quick Start

```bash
# 1. Work on your feature in a single commit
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

# 7. Push again -- updates existing CLs
git vcl push
```

## Commands

### `git vcl init`

Generates a `.virtual-cls.json` skeleton from your current commit's changed files. All files start in a single virtual CL -- edit the file to split them.

### `git vcl validate`

Checks that:
- Every changed file is assigned to exactly one virtual CL
- No file appears in multiple virtual CLs
- No assigned files are missing from the diff

### `git vcl push [--dry-run]`

Splits your commit into a chain of commits (one per virtual CL) and pushes to Gerrit. Each commit gets a deterministic Change-Id so re-pushing updates existing CLs.

Use `--dry-run` to see what would be pushed without actually pushing.

### `git vcl log`

Shows the virtual CL structure with Change-Ids and file assignments.

### `git vcl status`

Queries Gerrit for the review status of each virtual CL.

## `.virtual-cls.json` Format

```json
{
  "version": 1,
  "base_change_id": "I045c...",
  "upstream": "origin/master",
  "target_branch": "master",
  "virtual_cls": [
    {
      "id": "entity-layer",
      "title": "Add avatarEmail field to Account entity",
      "description": "Longer description for the commit message.",
      "reviewers": ["nitzan@google.com"],
      "depends_on": [],
      "files": [
        "java/com/google/gerrit/entities/Account.java",
        "java/com/google/gerrit/server/account/AccountDelta.java"
      ]
    },
    {
      "id": "rest-api",
      "title": "Add REST endpoint for avatar email",
      "reviewers": ["nasser@google.com"],
      "depends_on": ["entity-layer"],
      "files": [
        "java/com/google/gerrit/server/restapi/account/PutAvatarEmail.java"
      ]
    }
  ]
}
```

| Field | Description |
|-------|-------------|
| `base_change_id` | Change-Id from your original commit. Used to generate stable Change-Ids for virtual CLs. |
| `upstream` | Branch to diff against (default: `origin/master`) |
| `target_branch` | Gerrit target branch (default: `master`) |
| `remote_url` | Optional: override push URL |
| `virtual_cls[].id` | Unique identifier for the virtual CL |
| `virtual_cls[].title` | Commit subject line |
| `virtual_cls[].description` | Optional commit body |
| `virtual_cls[].reviewers` | Gerrit reviewers to add |
| `virtual_cls[].depends_on` | IDs of virtual CLs this depends on (controls commit order) |
| `virtual_cls[].files` | Files belonging to this virtual CL |

## How It Works

Under the hood, `git vcl push`:

1. Reads `.virtual-cls.json`
2. Creates a temporary branch from the merge-base with upstream
3. For each virtual CL (in dependency order):
   - Checks out only its files from your commit
   - Creates a commit with a deterministic Change-Id
4. Pushes the commit chain to `refs/for/<target_branch>`
5. Returns to your original branch (single commit untouched)

```
origin/master
  |
  +-- commit 1 (entity-layer)     Change-Id: Iaaa...
  |
  +-- commit 2 (proto-cache)      Change-Id: Ibbb...
  |
  +-- commit 3 (rest-api)         Change-Id: Iccc...
  |
  +-- commit 4 (frontend)         Change-Id: Iddd...  <-- pushed
```

Gerrit shows these as a **relation chain**. Each CL is independently reviewable.

## Example

See [examples/avatar-email](examples/avatar-email/) for a real-world `.virtual-cls.json` that splits an 18-file Gerrit CL into 4 focused virtual CLs.

## Limitations

- **File-level only**: Files are assigned to virtual CLs entirely. If one file has changes for multiple concerns, assign it to the earliest virtual CL in the chain.
- **Linear chain**: Virtual CLs form a linear commit chain. Diamond dependencies are flattened.
- **Gerrit only**: Uses Gerrit's `refs/for/` push model. Not compatible with GitHub PRs.

## License

MIT
