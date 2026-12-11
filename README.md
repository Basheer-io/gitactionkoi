# gitactionkoi

A GitHub Action that puts a hand-drawn koi animation on your profile. It swims over a pixel-art lake I made. Zero config if you want, fully customizable if you don't.

## Why this exists

I wanted a koi pond on my GitHub profile. Found `git-koi` which generates the fish, but the background was just a simple geometric SVG. Spent a weekend drawing a proper lake — depth variations, ripple clusters, mossy stones, submerged rocks, floating leaves, the works. Wrapped it up so anyone can use it without touching ImageMagick or cron syntax.

## What you get

- **A living lake** — 512×512, hand-placed pixels. Dark emerald deeps, turquoise shallows, organic ripples, rocks you can see through the water, vegetation, shoreline transitions.
- **Koi that actually swim** — 120 frames, oval path, orange/white/gold varieties. The underlying action randomizes the path slightly each run so it never feels static.
- **Two ways to use it** — drop-in reusable workflow (simplest) or composite action (if you want control).

## Quickest start

Create `.github/workflows/koi.yml` in your repo:

```yaml
name: Daily Koi

on:
  schedule:
    - cron: "5 0 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  koi:
    uses: Basheer-io/gitactionkoi/.github/workflows/koi-reusable.yml@main
    secrets:
      github-token: ${{ secrets.GITHUB_TOKEN }}
```

Push. Wait ~30 seconds. You'll have `koi/koi.gif` and `koi/koi.png` in your repo.

Embed it anywhere:

```markdown
![Koi](https://raw.githubusercontent.com/YOUR-USERNAME/YOUR-REPO/main/koi/koi.gif)
```

## If you want more control

Use the composite action directly in your workflow:

```yaml
jobs:
  koi:
    runs-on: ubuntu-latest
    steps:
      - uses: Basheer-io/gitactionkoi@main
        with:
          lake-image: "builtin"      # or "assets/my-lake.png"
          koi-count: "3"             # 1-5
          output-dir: "pond"         # default: "koi"
          commit-message: "🐟 fresh batch"
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Using your own lake

Drop a 512×512 PNG at `assets/my-lake.png` in your repo, then point to it:

```yaml
# reusable workflow
with:
  lake-image: "assets/my-lake.png"

# composite action
with:
  lake-image: "assets/my-lake.png"
```

Other sizes work but 512×512 lines up perfectly with the koi canvas.

## Scheduling

| When | Cron |
|------|------|
| Daily midnight UTC | `"5 0 * * *"` |
| Daily 6 AM UTC | `"0 6 * * *"` |
| Weekly Monday | `"0 0 * * 1"` |
| Every 6 hours | `"0 */6 * * *"` |

The `workflow_dispatch` trigger lets you run it manually from the Actions tab anytime.

## What the repo looks like

```
gitactionkoi/
├── .github/workflows/
│   ├── koi-reusable.yml    # call this from other repos
│   └── test.yml            # self-test
├── action.yml               # composite action entry point
├── assets/
│   ├── lake.png            # the lake (512×512)
│   └── lake.svg            # original reference
├── examples/               # copy-paste ready workflows
│   ├── basic.yml
│   ├── custom-lake.yml
│   ├── composite-action.yml
│   └── multiple-koi.yml
└── README.md
```

## Requirements

Just `contents: write` permission in your workflow. `GITHUB_TOKEN` is automatic.

```yaml
permissions:
  contents: write
```

## Credits

- **Koi generation**: [yalongwastaken/git-koi](https://github.com/yalongwastaken/git-koi) — does the heavy lifting
- **Lake**: Drew this myself over a weekend. Took longer than I'd admit.
- **Inspiration**: Those indie games where you stare at the water for 20 minutes before playing.

## License

MIT. Do whatever.

---

Made by [Basheer-io](https://github.com/Basheer-io). If you use it and like it, star the repo — lets me know it's not just me staring at koi at 2 AM.