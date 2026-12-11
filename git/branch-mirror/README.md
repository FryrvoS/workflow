
# @git/branch-mirror

is this mainly use for fork there are no really better then just merge remote by your self but it um.. 
look better to do like this and it better to keep change track

### usage

```yaml
name: branch-mirror

on:
  schedule:
    - cron: "0 * * * *"
  workflow_dispatch:

jobs:
  mirror:
    uses: fryrvo/workflow/.forgejo/workflows/git_branch-mirror.yml@main
    secrets:
      MIRROR_USER: ${{ secrets.SYNC_USER }}
      MIRROR_TOKEN: ${{ secrets.SYNC_TOKEN }}
```

.forgejo/workflow_config.yml
```bash
UPSTREAM_MIRROR_REPO=https://codeberg.org/forgejo/forgejo.git
UPSTREAM_MIRROR_BRANCH=forgejo
UPSTREAM_MIRROR_TARGET_BRANCH=upstream
```

user name use
```
SYNC_USER
```

token
```
SYNC_TOKEN
```

this can be change