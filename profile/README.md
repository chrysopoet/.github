![chrysopoet — A walled garden for local AI.](https://raw.githubusercontent.com/chrysopoet/.github/main/profile/banner.png)

## Composable Rust building blocks for local AI

Small, independent Rust tools and libraries for running AI models and coding agents locally on your own hardware — **easy to start with one command, composable down to raw primitives when you want full control.**

Every tool follows the same naming rule: one plain-English verb (`poet-sandbox`, `poet-filter`, `poet-fit`, `poet-eval`, `poet-proxy`, …), usable directly as `poet-<verb>` or through the single [`poet`](https://github.com/chrysopoet/poet) front-door CLI (`poet <verb>`).

### Quick start (macOS Apple silicon)

Install the starter bundle (the `poet` front door plus the five everyday tools):

```sh
brew install chrysopoet/tap/poet
```

Or install any single block standalone (`brew install chrysopoet/tap/poet-sandbox`, `poet-filter`, `poet-fit`, `poet-eval`, `poet-proxy`).

Try a hardware-isolated command in any Git repository, inspect what it wrote, and apply or discard it:

```sh
poet sandbox -- sh -c 'echo hello > greeting.txt'
poet sandbox diff
poet sandbox apply    # or: poet sandbox discard
```

Run `poet` with no arguments to see installed verbs, or `poet doctor` to check your setup.

---

### Where should I start?

- **Want to run an AI coding agent safely without touching your files?** Start with [**`poet-sandbox`**](https://github.com/chrysopoet/sandbox) (`poet sandbox`).
- **Want to cut noisy build/test logs before feeding them to an LLM?** Start with [**`poet-filter`**](https://github.com/chrysopoet/filter) (`cargo test 2>&1 | poet filter`).
- **Want to know if a GGUF or MLX model fits in RAM before downloading or loading it?** Start with [**`poet-fit`**](https://github.com/chrysopoet/fit) (`poet fit ...`).
- **Want to compare two prompts, models, or commands with real statistics?** Start with [**`poet-eval`**](https://github.com/chrysopoet/eval) (`poet eval ...`).
- **Want to give a sandbox or CI job API access without exposing secrets?** Start with [**`poet-proxy`**](https://github.com/chrysopoet/proxy) (`poet proxy run --allow ...`).

---

<details>
<summary>Tool reference and installation options</summary>

### Stage 1 · Start here (Starter bundle via `poet`)

Five focused tools you can try in under five minutes. Every one works standalone or via `poet <verb>`.

| Repository | CLI / Crate | What it does |
|---|---|---|
| [<img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/poet.png" width="56" height="56" alt=""><br>**poet**](https://github.com/chrysopoet/poet) | `poet` (`poet-cli`) | Thin front-door dispatcher (`poet <verb>` → `poet-<verb>`), status overview, `poet list`, and `poet doctor`. |
| [<img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/sandbox.png" width="56" height="56" alt=""><br>**sandbox**](https://github.com/chrysopoet/sandbox) | `poet-sandbox` | Hardware-isolated Linux VM and native sandbox for coding agents: copy-on-write diffs, bash checkpoint/rewind, parallel forks, signed Ed25519 + ML-DSA-65 receipts, compound shell `exec`, agent hooks, and MCP server. |
| [<img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/filter.png" width="56" height="56" alt=""><br>**filter**](https://github.com/chrysopoet/filter) | `poet-filter` | Deterministic pipe filter (unified batch/streaming SWAR engine) that cuts noisy command output while preserving every error, panic, and traceback within a character budget, plus locator-backed evidence projections. |
| [<img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/fit.png" width="56" height="56" alt=""><br>**fit**](https://github.com/chrysopoet/fit) | `poet-fit` | Local model fact database and pre-load RAM / KV-cache fit predictor (`poet-fit-calc`) for GGUF and MLX models, including hybrid, sliding-window, sub-4-bit/TurboQuant, and block-sparse (DeepSeek NSA / MoBA) decode rooflines. |
| [<img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/eval.png" width="56" height="56" alt=""><br>**eval**](https://github.com/chrysopoet/eval) | `poet-eval` | Reproducible benchmark and evaluation runner (`poet-eval quick` + declarative TOML specs) with exact statistical comparisons, LLM-serving quality gates, tokenizer-invariant BPB / centered CORE metrics, and regression gates. |
| [<img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/proxy.png" width="56" height="56" alt=""><br>**proxy**](https://github.com/chrysopoet/proxy) | `poet-proxy` | Secret-substituting egress allowlist proxy with post-quantum `X25519MLKEM768` TLS inspection for sandboxes, containers, and CI runners. |

### Stage 2 · Go further (Blueprints & deeper control)

Compose multiple blocks into full workflows, embed the process VM engine directly, or build verified local coding agents and architecture simulations.

| Repository | CLI / Crate | What it does |
|---|---|---|
| [<img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/examples.png" width="56" height="56" alt=""><br>**examples**](https://github.com/chrysopoet/examples) | Blueprints | Runnable Level 1, Level 2, and Level 3 blueprints composing `poet-*` blocks (and `order budget`) into sandboxed agent runners, parallel evals, and hardware-aware model launchers. |
| [<img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/vm.png" width="56" height="56" alt=""><br>**vm**](https://github.com/chrysopoet/vm) | `poet-vm` | No-guest-kernel Linux process VM and snapshot-image toolkit in Rust (powers `poet-sandbox`). |
| [<img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/agent.png" width="56" height="56" alt=""><br>**agent**](https://github.com/chrysopoet/agent) | `poet-agent` | Verified local coding-agent primitives in Rust: exact file edits, resumable sessions, tool-call validation, forced-token action masking, shared-prefix Pass@k rollouts, procedural skill distillation, and trace replay. |
| [<img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/lab.png" width="56" height="56" alt=""><br>**lab**](https://github.com/chrysopoet/lab) | `lab-sim`, `lab-virtual-engine`, `lab-arch` | Experimental Rust tools for offline execution-graph simulation, virtual reference inference (`Trace` v3), and weight-free decoder and KV-decode roofline analysis (SWA, TurboQuant, DeepSeek NSA/MoBA, speculative decoding). |
| [**homebrew-tap**](https://github.com/chrysopoet/homebrew-tap) | Homebrew tap | Prebuilt macOS Apple silicon formulae for `poet` and standalone `poet-*` CLIs. |

### Stage 3 · Foundation Rust crates

Zero internal dependencies — adopt individually in your own Rust projects or compose into custom local-AI infrastructure.

| Repository | Crate | What it does |
|---|---|---|
| [<img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/workspace.png" width="56" height="56" alt=""><br>**workspace**](https://github.com/chrysopoet/workspace) | `poet-workspace` | Cross-tool project workspaces, per-product data directories, and live-process holds. |
| [<img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/seal.png" width="56" height="56" alt=""><br>**seal**](https://github.com/chrysopoet/seal) | `poet-seal` | Hash-chained Ed25519 + ML-DSA-65 signed audit records for Rust libraries. |

Cross-platform process supervision and machine-wide memory/disk admission budgeting live upstream in [`ordinith/order`](https://github.com/ordinith/order) over [`materith/matter`](https://github.com/materith/matter).

</details>

---

All public repositories are dual-licensed under **MIT OR Apache-2.0**.

**Our projects** · [cr8ops](https://github.com/cr8ops) · [Apeiron Garden](https://github.com/apeiron-garden) · [Chrysopoet](https://github.com/chrysopoet) · [Materith](https://github.com/materith) · [Ordinith](https://github.com/ordinith)
