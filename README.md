# 🐟 gitactionkoi — Koi Animation with Lake Background

A **beginner-friendly GitHub Action** that generates a beautiful koi fish animation swimming over a handcrafted pixel-art lake. Zero config required — just add one workflow file.

![Demo](https://raw.githubusercontent.com/Basheer-io/gitactionkoi/main/assets/lake.png)

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🎨 **Handcrafted lake** | 512×512 pixel-art lake with depth, ripples, rocks, shoreline, vegetation |
| 🐟 **Living koi** | Orange/white/gold koi with natural swimming animation (120 frames) |
| ⚡ **Zero config** | Works out of the box with built-in lake |
| 🔧 **Customizable** | Use your own lake, adjust koi count, output directory |
| 📦 **Two usage modes** | Reusable workflow (simplest) or Composite action (flexible) |
| 🌙 **Nightly updates** | Schedule automatic regeneration |

---

## 🚀 Quick Start (30 seconds)

### Option 1: Reusable Workflow — *Easiest*

Create `.github/workflows/koi.yml` in **your repo**:

```yaml
name: 🐟 Daily Koi

on:
  schedule:
    - cron: "5 0 * * *"   # Daily at 00:05 UTC
  workflow_dispatch:      # Manual trigger

permissions:
  contents: write

jobs:
  koi:
    uses: Basheer-io/gitactionkoi/.github/workflows/koi-reusable.yml@main
    secrets:
      github-token: ${{ secrets.GITHUB_TOKEN }}
```

**That's it.** Commit → Action runs → `koi/koi.gif` appears in your repo.

---

### Option 2: Composite Action — *More Control*

Create `.github/workflows/koi.yml`:

```yaml
name: 🐟 Custom Koi

on:
  schedule:
    - cron: "0 6 * * *"   # Daily at 6 AM UTC
  workflow_dispatch:

permissions:
  contents: write

jobs:
  koi:
    runs-on: ubuntu-latest
    steps:
      - uses: Basheer-io/gitactionkoi@main
        with:
          lake-image: "builtin"        # or "assets/my-lake.png"
          koi-count: "2"               # 1-5 koi
          output-dir: "my-koi-folder"  # custom output
          commit-message: "🐟 Fresh koi!"
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

---

## 📁 What Gets Generated

```
your-repo/
├── koi/                    # or your custom output-dir
│   ├── koi.gif            # Animated koi swimming (120 frames)
│   ├── koi.png            # Static frame
│   └── lake.png           # Lake background used
```

**Embed in your README/profile:**

```markdown
![Koi](https://raw.githubusercontent.com/YOUR-USERNAME/YOUR-REPO/main/koi/koi.gif)
```

---

## ⚙️ Configuration Options

### Reusable Workflow Inputs

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `lake-image` | string | `assets/lake.png` | Path to lake image. Use `assets/lake.png` for built-in, or `assets/my-lake.png` for your own |
| `koi-count` | string | `1` | Number of koi (1-5) |
| `output-dir` | string | `koi` | Output directory |
| `commit-message` | string | `🐟 Update koi animation` | Commit message |
| `branch` | string | `""` | Target branch (empty = current) |

### Composite Action Inputs

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `lake-image` | string | `builtin` | `builtin` for included lake, or path like `assets/my-lake.png` |
| `koi-count` | string | `1` | Number of koi (1-5) |
| `output-dir` | string | `koi` | Output directory |
| `commit-message` | string | `🐟 Update koi animation` | Set empty `""` to skip auto-commit |
| `github-token` | string | **required** | `${{ secrets.GITHUB_TOKEN }}` |

---

## 🎨 Using Your Own Lake

1. Add your lake image to your repo: `assets/my-lake.png` (512×512 recommended)
2. Reference it in the workflow:

**Reusable workflow:**
```yaml
with:
  lake-image: "assets/my-lake.png"
```

**Composite action:**
```yaml
with:
  lake-image: "assets/my-lake.png"
```

> **Tip:** The lake should be 512×512 for perfect alignment. Other sizes work but may crop/scale.

---

## 📅 Scheduling Examples

| Schedule | Cron | Description |
|----------|------|-------------|
| Daily midnight | `"5 0 * * *"` | 00:05 UTC daily |
| Daily 6 AM | `"0 6 * * *"` | 06:00 UTC daily |
| Weekly Monday | `"0 0 * * 1"` | Monday midnight |
| Every 6 hours | `"0 */6 * * *"` | 4× daily |

---

## 🔐 Required Permissions

Your workflow needs `contents: write` permission:

```yaml
permissions:
  contents: write
```

The `GITHUB_TOKEN` secret is automatically available — no setup needed.

---

## 🛠️ Advanced: Multiple Koi with Custom Positions

The underlying `git-koi` action generates 1-5 koi with randomized paths. For precise control, fork and modify the generation step.

---

## 📦 Repository Structure

```
gitactionkoi/
├── .github/workflows/
│   └── koi-reusable.yml      # Reusable workflow (call this)
├── action.yml                 # Composite action (use this)
├── assets/
│   ├── lake.png              # Built-in 512×512 handcrafted lake
│   └── lake.svg              # Original SVG reference
├── examples/
│   ├── basic.yml             # Simplest reusable workflow
│   ├── custom-lake.yml       # Using your own lake
│   ├── composite-action.yml  # Composite action example
│   └── multiple-koi.yml      # 3 koi example
└── README.md                 # This file
```

---

## 🤝 Contributing

1. Fork this repo
2. Add your lake to `assets/` (512×512, pixel-art style)
3. Update `examples/` with your use case
4. Open a PR

---

## 📄 License

MIT — Use freely in personal/commercial projects.

---

## 🙏 Credits

- **Koi generation**: [yalongwastaken/git-koi](https://github.com/yalongwastaken/git-koi)
- **Lake pixel art**: Handcrafted by [Basheer-io](https://github.com/Basheer-io)
- **Inspiration**: Premium indie pixel-art environments

---

**Made with ☕ by [Basheer-io](https://github.com/Basheer-io)**