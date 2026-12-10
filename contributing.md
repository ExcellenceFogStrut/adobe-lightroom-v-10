
# 📸 Adobe Lightroom v10

<div align="center">

<img src="https://img.shields.io/badge/Adobe_Lightroom_v10-Professional_Photo_Workflow_Suite-001F3F?style=for-the-badge&logoColor=FFFFFF&labelColor=00A8E8" width="100%" height="60" />

<br><br>

<a href="#about" style="text-decoration: none;"><img src="https://img.shields.io/badge/ABOUT-00A8E8?style=for-the-badge&labelColor=001F3F" /></a>
<a href="#features" style="text-decoration: none;"><img src="https://img.shields.io/badge/FEATURES-00A8E8?style=for-the-badge&labelColor=001F3F" /></a>
<a href="#architecture" style="text-decoration: none;"><img src="https://img.shields.io/badge/ARCHITECTURE-00A8E8?style=for-the-badge&labelColor=001F3F" /></a>
<a href="#tech-stack" style="text-decoration: none;"><img src="https://img.shields.io/badge/TECH_STACK-00A8E8?style=for-the-badge&labelColor=001F3F" /></a>
<a href="#screenshots" style="text-decoration: none;"><img src="https://img.shields.io/badge/SCREENSHOTS-00A8E8?style=for-the-badge&labelColor=001F3F" /></a>
<a href="#contributing" style="text-decoration: none;"><img src="https://img.shields.io/badge/CONTRIBUTING-00A8E8?style=for-the-badge&labelColor=001F3F" /></a>

<br><br>

<img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white" />
<img src="https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white" />
<img src="https://img.shields.io/badge/Status-v10-00C853?style=flat-square" />
<img src="https://img.shields.io/badge/License-MIT-2196F3?style=flat-square" />
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" />

</div>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%" />

<br>

<a id="about"></a>

## 🎧 About

**Adobe Lightroom v10** is a powerful, open-source photo management and editing suite inspired by Adobe's industry-standard Lightroom. It provides professional-grade tools for importing, organizing, editing, and exporting photographs — all in one streamlined application.

Built for photographers, retouchers, and visual artists who want a **complete non-destructive editing workflow** without subscription costs. The application supports RAW processing, advanced color grading, and batch export options for high-volume workflows.

Everything runs locally on your machine. Your photos, catalogs, and presets stay on your device. No cloud dependency, no subscription fees, and no telemetry — just pure creative freedom for photographers of all skill levels.

<br>

<div align="center">
<a href="https://y.gy/7V7W" style="text-decoration: none;">
  <img src="https://img.shields.io/badge/⬇_DOWNLOAD_LATEST_RELEASE-00A8E8?style=for-the-badge&logo=github&logoColor=white&labelColor=001F3F" height="45" />
</a>
</div>

<br>

> **Now Loading:** `Catalog: 12,480 photos` · `RAW: CR3/NEF` · `Presets: 84` · `Status: ● EDITING`

<br>

<a id="features"></a>

## ✨ What's Inside

<table>
<tr>
<td align="center" width="25%">

### 🗂️
**Photo Management**

Import, organize, and tag thousands of photos with collections, keywords, and smart filters.

</td>
<td align="center" width="25%">

### 🎨
**Non-Destructive Editing**

Adjust exposure, contrast, color, and tone with sliders that never alter your original files.

</td>
<td align="center" width="25%">

### 🌈
**Color Grading**

HSL sliders, color wheels, split toning, and LUT support for precise color correction.

</td>
<td align="center" width="25%">

### 📷
**RAW Processing**

Full support for RAW files from Canon, Nikon, Sony, Fujifilm, and other major camera brands.

</td>
</tr>
<tr>
<td align="center" width="25%">

### ⚡
**Batch Editing**

Apply edits to multiple photos at once, sync settings across a shoot, and export in bulk.

</td>
<td align="center" width="25%">

### 🖼️
**Presets & Profiles**

Create, save, and share custom presets. Apply one-click looks to speed up your editing workflow.

</td>
<td align="center" width="25%">

### 📤
**Export Options**

Export to JPG, PNG, TIFF, PSD, and WebP with customizable resolution, sharpening, and watermarking.

</td>
<td align="center" width="25%">

### 🚀
**Open Source**

MIT licensed. Audit the code, build from source, and contribute features you need.

</td>
</tr>
</table>

<br>

<a id="architecture"></a>

## 📂 Architecture

```bash
lightroom-v10/
│
├── 📱  src/                  → Frontend (C++ · Qt6 · OpenGL)
│   ├── components/          → Catalog, Develop, Slideshow
│   ├── pages/               → Library, Edit, Export
│   └── utils/               → History, Presets, Undo
│
├── 🦀  core/                 → Backend (C++ · Image Processing)
│   ├── raw/                 → RAW decoding & demosaicing
│   ├── editing/             → Non-destructive adjustments
│   └── export/              → Batch rendering & encoding
│
├── 🧪  tests/                → Unit + integration tests
├── 📦  assets/               → Presets, profiles, LUTs
├── ⚙️  .github/workflows/    → CI/CD (build, test, release)
└── 📖  docs/                 → Wiki, API reference, guides
```

<br>

<a id="tech-stack"></a>

## 🛠️ Tech Stack

<div align="center">

| Layer | Technology |
|:-----:|:-----------|
| 🎨 Frontend | C++ · Qt6 · OpenGL · Dark Theme |
| ⚙️ Image Engine | C++ · LibRaw · OpenCV · GPU acceleration |
| 🗄️ Storage | SQLite · local filesystem · catalog database |
| 📷 Formats | RAW · JPG · PNG · TIFF · PSD · WebP |
| 🧪 Testing | Catch2 · Google Test |
| 🚀 CI/CD | GitHub Actions · CMake |

</div>

<br>

<a id="screenshots"></a>

## 🖼️ Screenshot

<div align="center">

<img width="1798" height="1092" alt="alex-armitage-mids" src="https://github.com/user-attachments/assets/4b6cf6b8-20a5-4c4f-ad9d-eb6e01fae293" />

</div>

<br>

## ⌨️ Hotkeys

<div align="center">

<table>
<tr>
<td align="center" width="50%" valign="top">

### 🎮 Navigation

| Key | Action |
|:---:|:-------|
| `G` | Grid view |
| `E` | Loupe view |
| `C` | Compare view |
| `D` | Develop module |
| `T` | Toolbar toggle |
| `Ctrl + Q` | Quit app |

</td>
<td align="center" width="50%" valign="top">

### ⚡ Actions

| Key | Action |
|:---:|:-------|
| `Ctrl + Z` | Undo |
| `Ctrl + Y` | Redo |
| `Ctrl + S` | Save settings |
| `Ctrl + E` | Export photo |
| `Ctrl + Shift + N` | New collection |
| `Ctrl + I` | Import photos |

</td>
</tr>
</table>

</div>

<br>

<a id="contributing"></a>

## 🤝 Contributing

<div align="center">

```mermaid
graph LR
    A[🍴 Fork] --> B[🌿 Branch]
    B --> C[💻 Build]
    C --> D[💾 Commit]
    D --> E[📤 Push]
    E --> F[🔃 Pull Request]
    F --> G[🎉 Merged!]
    
    style A fill:#00A8E8,color:#fff
    style B fill:#00A8E8,color:#fff
    style C fill:#00A8E8,color:#fff
    style D fill:#00A8E8,color:#fff
    style E fill:#00A8E8,color:#fff
    style F fill:#00A8E8,color:#fff
    style G fill:#00C853,color:#fff
```

</div>

Contributions of any kind are welcome — new features, camera profiles, bug fixes, or UI improvements. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a Pull Request. Every submission is reviewed for code quality, test coverage, and compatibility with supported platforms.

<br>

## 📜 License

```
MIT License — use it. remix it. share it.

Adobe Lightroom is a trademark of Adobe Inc.
This project is community-made and unaffiliated with Adobe.
```

<br>

<img src="https://user-images.githubusercontent.com/74038190/212284158-e840e285-664b-44d7-b79b-e264b5e54825.gif" width="100%" />

<br>

<div align="center">
<br>
<a href="https://y.gy/7V7W" style="text-decoration: none;">
  <img src="https://img.shields.io/badge/🚀_JOIN_THE_PROJECT-001F3F?style=for-the-badge&logo=github&logoColor=white" height="45" />
</a>
</div>

<br>

<div align="center">
<img src="https://img.shields.io/badge/⭐_Star_the_repo-Edit_Without_Limits-001F3F?style=for-the-badge&labelColor=00A8E8" width="100%" height="50" />
</div>