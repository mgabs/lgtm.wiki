# 2. Installation & Setup

## 2. Installation & Setup

### Via Homebrew (macOS & Linux)
```bash
brew install mgabs/tap/lgtm
```

> **Note on Homebrew Tap Updates**:
> LGTM's CI/CD pipeline automatically updates the formula in `mgabs/homebrew-tap` with verified SHA-256 checksums on each release. Binaries are available for macOS (`arm64`, `x86_64`) and Linux (`x86_64`).

### From Source (Cargo)
```bash
# Install directly from GitHub
cargo install --git https://github.com/mgabs/lgtm.git

# Or clone and build optimized release binary
git clone https://github.com/mgabs/lgtm.git
cd lgtm
make release
cp target/release/lgtm /usr/local/bin/lgtm
```

### Requirements
- **OS**: macOS, Linux, Windows (via WSL2 or Windows Terminal)
- **Git**: Git 2.20+ installed
- **PR features**: GitHub uses Git/API/`gh`; public listings and stored patches can fall back to anonymous HTTPS via `curl`. Private reads, discussions, and writes require authentication. Azure uses `az` with the `azure-devops` extension.
- **Terminal**: Modern UTF-8 terminal with 256-color or TrueColor support (Ghostty, iTerm2, Alacritty, Kitty, WezTerm, Tmux)

---

---
[[Back to Table of Contents|Home]]
