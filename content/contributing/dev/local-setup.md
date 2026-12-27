+++
title = "Local Setup"
description = "Full local dev environment — Zola, mise, submodules, the data repos, and validation scripts."
weight = 10
+++

The fast path for newcomers is [Quickstart](@/getting-started/quickstart.md).
This page covers the *full* dev environment for theme, pipeline, and
content-validation work.

## Prerequisites

- **Git** — version control
- **[mise](https://mise.jdx.dev/)** installs the versions in `mise.toml` and runs the project tasks.
- The website uses Zola 0.23.6, Python 3.12, uv and Node.js 22. Node bundles the Meridian scripts.

## Quick start

### 1. Clone with submodules

The commands below use public HTTPS URLs, including for submodules that default to SSH. The `-c` options apply only to the new clone. If you already use GitHub SSH keys, you can omit those options.

```sh
git clone --recursive \
  -c submodule.content.url=https://github.com/wheelofheaven/data-content.git \
  -c submodule.data/library.url=https://github.com/wheelofheaven/data-library.git \
  https://github.com/wheelofheaven/www.wheelofheaven.world.git
cd www.wheelofheaven.world
```

Or if already cloned:

```sh
git submodule update --init --recursive
```

### 2. Install mise

```sh
# macOS
brew install mise

# or via installer
curl https://mise.run | sh
```

Add to your shell:

```sh
echo 'eval "$(mise activate zsh)"' >> ~/.zshrc
```

### 3. Install the project tools

```sh
mise install
```

### 4. Start dev server

```sh
mise run serve
```

Open the URL printed by `mise run serve`. It picks the first free port starting at 1111.

For a full review of [Meridian](@/components/meridian.md), run
`mise run meridian` and then `mise run preview-meridian`. This serves all
ten editions on port 18348 with the website’s headers and redirect rules.

## Per-repo setup

### www.wheelofheaven.world

The quick start above checks out the website with Meridian in `themes/meridian/`. This theme ships in the website repository.

### api.wheelofheaven.world

```sh
git clone --recursive \
  -c submodule.data/content.url=https://github.com/wheelofheaven/data-content.git \
  -c submodule.data/library.url=https://github.com/wheelofheaven/data-library.git \
  -c submodule.data/bibliography.url=https://github.com/wheelofheaven/data-bibliography.git \
  https://github.com/wheelofheaven/api.wheelofheaven.world.git
cd api.wheelofheaven.world
mise install
mise run serve
```

### bifrost (shared theme)

```sh
git clone https://github.com/wheelofheaven/bifrost.git
cd bifrost
# shared tokens and the original theme
```

### data-content (content editing)

```sh
git clone https://github.com/wheelofheaven/data-content.git
cd data-content
python scripts/validate.py    # check content
```

## mise tasks

Run `mise tasks` from the repository you are working in. The website provides the following commands.

```sh
mise run serve    # dev server (full site — all 10 locales)
mise run build-prod  # production build
mise run check    # validate site
mise run clean    # remove build output

# www only — fast loops for theme work, see Fast Theme Loop
mise run dev      # English-only preview
mise run dev-lean # skip the generated source pages too
mise run css      # update styles with the HTML held fixed
```

## Submodule workflow

### Update submodules

```sh
# update all submodules to latest
git submodule update --remote

# update a specific submodule
git submodule update --remote content
```

### After updating

```sh
git add content
git commit -m "Update content submodule"
git push
```

### Working inside a submodule

```sh
cd content   # or themes/bifrost

# make changes
git add .
git commit -m "Your changes"
git push

# back to parent
cd ..
git add content
git commit -m "Update content submodule"
```

## Development workflows

### Content changes

1. Edit files in the `content/` submodule
2. Preview with `mise run serve`
3. Commit to the `data-content` repo
4. Update submodule pointer in www

### Theme changes

1. Edit `themes/meridian/` in `www.wheelofheaven.world`.
2. Run `mise run meridian`, then `mise run preview-meridian`.
3. Open the [local preview](http://127.0.0.1:18348/) and follow the
   [Meridian checks](@/components/meridian.md).
4. Commit the theme and any changed bundles in the website repository.

### Validation

```sh
# content validation
cd content
python scripts/validate.py

# translation coverage
python scripts/i18n_dashboard.py
```

## Directory layout after setup

```
wheelofheaven/
├── www.wheelofheaven.world/
│   ├── content/          # ← data-content
│   ├── data/library/     # ← data-library
│   ├── themes/meridian/  # active website theme
│   └── themes/bifrost/   # ← bifrost
├── api.wheelofheaven.world/
│   ├── data/bibliography/ # ← data-bibliography
│   ├── data/content/     # ← data-content
│   └── data/library/     # ← data-library
├── bifrost/              # standalone for dev
├── data-content/         # standalone for editing
├── data-library/         # standalone for editing
├── data-images/          # image pipeline
└── docs.wheelofheaven.world/
```

## Troubleshooting

### "Template not found"

Check that `themes/meridian/templates/` exists in the website checkout. If the missing template belongs to the shared Bifrost theme, initialize its submodule.

```sh
git submodule update --init themes/bifrost
```

### "Content not found"

Ensure the `content` submodule is initialized:

```sh
git submodule update --init content
```

### "Zola not found"

Install via mise:

```sh
mise install
```

Or check that your `PATH` includes Zola.

### Build errors

Check Zola version:

```sh
zola --version   # the website pins 0.23.6
```

Run diagnostics:

```sh
mise run check
```
