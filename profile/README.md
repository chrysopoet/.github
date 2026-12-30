![Chrysopoet — The art of transmutation.](https://raw.githubusercontent.com/chrysopoet/.github/main/profile/banner.svg)

## Composable Rust building blocks for local AI

Small, independent Rust components for running AI models and coding agents locally on existing hardware—led by offline hardware-isolated sandboxes on Apple silicon, secret-substituting egress proxies, and deterministic measurement and fit tools.

### Quick install (macOS Apple silicon)

```sh
brew install chrysopoet/tap/ampoule
```

Run an offline hardware-isolated command in any Git repository, review writes as a diff, rewind bash mutations, or fan out parallel VM clones:

```sh
ampoule run -- sh -c 'echo hello > greeting.txt'
ampoule diff
ampoule apply    # or: ampoule discard
```

See [`chrysopoet/examples`](https://github.com/chrysopoet/examples) for runnable end-to-end blueprints (sandboxed agent runner, parallel isolated evals, egress guard, hardware-aware model launcher, and budgeted rollouts).

---

### Isolation & Execution

| Repository | Description |
|---|---|
| [**ampoule**](https://github.com/chrysopoet/ampoule) | Local hardware-isolated sandbox for AI coding agents on Apple silicon: copy-on-write diffs, bash-level checkpoint/rewind, parallel forks, signed receipts, PreToolUse hooks, and MCP server (`ampoule-hook`). |
| [**belljar**](https://github.com/chrysopoet/belljar) | No-guest-kernel Linux process VM and snapshot-image toolkit in Rust. |
| [**spile**](https://github.com/chrysopoet/spile) | Secret-substituting egress allowlist proxy for sandboxes, containers, and CI runners. |

### Tier-0 Foundation

Zero internal dependencies—adopt individually or compose into larger systems.

| Repository | Description |
|---|---|
| [**workroom**](https://github.com/chrysopoet/workroom) | Cross-tool project workspaces, per-product data directories, and live-process holds. |
| [**sequester**](https://github.com/chrysopoet/sequester) | Cross-platform process-tree supervisor and physical memory footprint measurement. |
| [**touchmark**](https://github.com/chrysopoet/touchmark) | Hash-chained Ed25519 + ML-DSA-65 signed audit records for Rust libraries. |

### Hardware Fit, Measurement & Context

| Repository | Description |
|---|---|
| [**ledgerbook**](https://github.com/chrysopoet/ledgerbook) | Reproducible benchmark and evaluation runner with exact statistical comparisons. |
| [**condenser**](https://github.com/chrysopoet/condenser) | Deterministic pipe filter that cuts noisy command output while preserving every error, panic, and traceback within a character budget. |
| [**recipebook**](https://github.com/chrysopoet/recipebook) | Local model fact database and pre-load RAM/KV-cache fit predictor (`recipebook-fit`) for GGUF and MLX models. |
| [**damper**](https://github.com/chrysopoet/damper) | Machine-wide memory and disk admission budget with crash-safe lock permits and priority eviction hints. |

### Blueprints & Distribution

| Repository | Description |
|---|---|
| [**examples**](https://github.com/chrysopoet/examples) | Runnable blueprints composing Chrysopoet building blocks into sandboxed agent runners, parallel evals, and hardware-aware model launchers. |
| [**homebrew-tap**](https://github.com/chrysopoet/homebrew-tap) | Homebrew tap (`brew install chrysopoet/tap/ampoule`) for prebuilt macOS Apple silicon releases. |

---

All public repositories are dual-licensed under **MIT OR Apache-2.0**.

**Our projects** · [cr8ops](https://github.com/cr8ops) · [Apeiron Garden](https://github.com/apeiron-garden) · [Chrysopoet](https://github.com/chrysopoet) · [Materith](https://github.com/materith) · [Ordinith](https://github.com/ordinith)
