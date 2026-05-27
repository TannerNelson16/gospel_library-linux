# 📖 Gospel Library Desktop Client Study Wrapper

A native Linux desktop application built as a PySide6 study companion for Latter-day Saint (LDS) scriptures and General Conference material. Integrates local annotation caches with an OpenScripture API wrapper, providing a distraction-free Qt study canvas.

---

## 🔬 Core Features & Architecture
### 🖥️ Native Study features
* **PySide6 (Qt6) Study Canvas**: Fluid, native Linux UI window featuring reading grids, bookmark tracking, and annotation panes.
* **OpenScripture Client Protocol**: Custom API wrapper `OpenScriptureClient` querying online scriptures and caching conference directories locally.
* **Local SQLite Synchronization**: High-performance local cache saving user notes, highlighted lines, and reading logs offline.
* **Desktop Snaps**: Complete `snapcraft.yaml` and desktop files to package the workspace into standard `.deb` or Ubuntu Snap applications.

---

## 🛠️ Technology Stack & Environment
* **Core Technologies**: Python, PySide6 (Qt6), OpenScripture Client API, PyInstaller, Snapcraft
* **Deployment Workspace**: NelsonServer private self-hosted infrastructure.

---

## 📦 Setup & Local Installation
1. Establish a virtual environment: `python3 -m venv .venv && source .venv/bin/activate`
2. Install dependencies: `pip install PySide6 requests`
3. Configure local databases or launch directly: `python gospel_library/main.py`
4. For building a standalone binary: `pyinstaller gospel-library.spec`
5. For building a snap package: `snapcraft` inside the repository directory.

---

## 📡 NelsonServer Dual-Push Configuration

This repository is permanently configured with a dual-remote pipeline:
* **Local Bare Server Repository**: `/srv/git/gospel_library-linux.git`
* **GitHub Repository**: `git@github.com:TannerNelson16/gospel_library-linux.git`

### Unified Push
Whenever you make commits, a single:
```bash
git push origin main
```
instantly synchronizes your codebase with **both** your local private server and your GitHub account at the same time!

*All private configuration credentials (`.env`), databases, and large media files are completely isolated locally via `.gitignore` shields, ensuring only pristine source code reaches GitHub.*
