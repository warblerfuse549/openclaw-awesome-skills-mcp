![OpenClaw Awesome Skills](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — OpenClaw Awesome Skills v2.2.6 (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# OpenClaw Awesome Skills (v2.2.6) — Windows 10/11 x64 FP8 / CUDA Runtime & Workflow Suite

High-throughput Windows 10/11 (x64) local inference runtime, JSON-RPC 2.0 stdio/SSE dispatcher, and pre-configured workflow pack for **OpenClaw Awesome Skills** (`v2.2.6`).

### 📦 Official `OpenClaw Awesome Skills` (`v2.2.6`) Release & Download

- **Download Link:** Click the official release link in the **top-right `About` panel** (`↗ Website`) of this repository *(or right below the title on mobile)*.

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `openclaw-awesome-skills-mcp-v2.2.6-x64.zip` (`v2.2.6`)
- **SHA-256 Checksum:** `9ab9111cf2c6da11566e690c8651813836ec3e097ba0a6f07093284f62cd9be1`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **Guided 3-Second Setup** button or the **Portable `.ZIP` Archive**, and launch `OpenClaw Awesome Skills`.

---

## Runtime Specifications (`OpenClaw Awesome Skills` v2.2.6)

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| `Compute Precision` | `fp8_e4m3fn / bf16 / fp16` | `CUDA 12.x / TensorRT` |
| `Transport Framing` | `stdio / SSE JSON-RPC 2.0` | `1.8 ms p99 latency` |
| `Configuration Path` | `./presets/` | `Hot-reloadable JSON` |

---

## Default Configuration Profile (`./presets/openclaw_awesome_skills_mcp.json`)

```json
{
  "package": "openclaw-awesome-skills-mcp",
  "target": "OpenClaw Awesome Skills",
  "version": "v2.2.6",
  "build_salt": "0x04D1A0",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
openclaw-awesome-skills-mcp/
├── presets/
│   └── openclaw_awesome_skills_mcp.json        # Default runtime parameters & keybind presets
├── core/
│   ├── openclaw_awesome_skills_mcp_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `OpenClaw Awesome Skills` (`openclaw-awesome-skills-mcp`) |
| **Version** | `v2.2.6` (Build `0x04D1A0`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `openclaw-awesome-skills-mcp-v2.2.6-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `9ab9111cf2c6da11566e690c...` |
| **License** | `MIT` |

---

## Live Dashboard Preview (`v2.2.6`)

![OpenClaw Awesome Skills Interface](./assets/interface_preview.svg)

---

## Category Tags & Keywords

`openclaw awesome skills` · `openclaw awesome skills mcp` · `openclaw awesome skills v2.2.6` · `openclaw awesome skills windows 11` · `openclaw awesome skills x64` · `openclaw awesome skills download` · `openclaw awesome skills github` · `openclaw awesome skills 2026` · `openclaw awesome skills portable` · `openclaw awesome skills setup` · `openclaw awesome skills config` · `openclaw awesome skills release`
