![chrysopoet — A walled garden for local AI.](https://raw.githubusercontent.com/chrysopoet/.github/main/profile/banner.png)

## Composable Rust building blocks for local AI

Small, independent Rust tools and libraries for running AI models and coding agents locally on your own hardware — **easy to start with one command, composable down to raw primitives when you want full control.**

Every tool follows the same naming rule: one plain-English verb (`poet-sandbox`, `poet-filter`, `poet-fit`, `poet-eval`, `poet-proxy`, …), usable directly as `poet-<verb>` or through the single [`poet`](https://github.com/chrysopoet/poet) front-door CLI (`poet <verb>`).

### Quick start (macOS Apple silicon)

Install the starter bundle (the `poet` front door plus the five everyday tools):

```sh
brew install chrysopoet/tap/poet
```

Or install any single block standalone (`brew install chrysopoet/tap/poet-sandbox`, `poet-filter`, `poet-fit`, `poet-eval`, `poet-proxy`, `poet-budget`).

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
| [**poet**](https://github.com/chrysopoet/poet) | `poet` (`poet-cli`) | Thin front-door dispatcher (`poet <verb>` → `poet-<verb>`), status overview, and `poet doctor`. |
| [**sandbox**](https://github.com/chrysopoet/sandbox) | `poet-sandbox` | Hardware-isolated Linux VM and native sandbox for coding agents: copy-on-write diffs, bash checkpoint/rewind, parallel forks, signed receipts, and agent hooks. |
| [**filter**](https://github.com/chrysopoet/filter) | `poet-filter` | Deterministic pipe filter that cuts noisy command output while preserving every error, panic, and traceback within a character budget. |
| [**fit**](https://github.com/chrysopoet/fit) | `poet-fit` | Local model fact database and pre-load RAM / KV-cache fit predictor (`poet-fit-calc`) for GGUF and MLX models. |
| [**eval**](https://github.com/chrysopoet/eval) | `poet-eval` | Reproducible benchmark and evaluation runner with exact statistical comparisons and regression gates. |
| [**proxy**](https://github.com/chrysopoet/proxy) | `poet-proxy` | Secret-substituting egress allowlist proxy for sandboxes, containers, and CI runners. |

### Stage 2 · Go further (Blueprints & deeper control)

Compose multiple blocks into full workflows, gate machine-wide memory across concurrent models and sandboxes, or embed the process VM engine directly.

| Repository | CLI / Crate | What it does |
|---|---|---|
| [**examples**](https://github.com/chrysopoet/examples) | Blueprints | Runnable Level 1, Level 2, and Level 3 blueprints composing `poet-*` blocks into sandboxed agent runners, parallel evals, and hardware-aware model launchers. |
| [**budget**](https://github.com/chrysopoet/budget) | `poet-budget` | Machine-wide memory and disk admission budget with crash-safe lock permits and priority eviction hints. |
| [**vm**](https://github.com/chrysopoet/vm) | `poet-vm` | No-guest-kernel Linux process VM and snapshot-image toolkit in Rust (powers `poet-sandbox`). |
| [**homebrew-tap**](https://github.com/chrysopoet/homebrew-tap) | Homebrew tap | Prebuilt macOS Apple silicon formulae for `poet` and every standalone `poet-*` CLI. |

### Stage 3 · Foundation Rust crates

Zero internal dependencies — adopt individually in your own Rust projects or compose into custom local-AI infrastructure.

| Repository | Crate | What it does |
|---|---|---|
| [**workspace**](https://github.com/chrysopoet/workspace) | `poet-workspace` | Cross-tool project workspaces, per-product data directories, and live-process holds. |
| [**proc**](https://github.com/chrysopoet/proc) | `poet-proc` | Cross-platform process-tree supervisor and physical memory footprint measurement. |
| [**seal**](https://github.com/chrysopoet/seal) | `poet-seal` | Hash-chained Ed25519 + ML-DSA-65 signed audit records for Rust libraries. |

</details>

---

All public repositories are dual-licensed under **MIT OR Apache-2.0**.

<details>
<summary>Products</summary>

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/chrysopoet/poet"><img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/poet.png" width="56" height="56" alt=""><br><strong>poet</strong></a><br>Find installed tools and run them from one command.</td>
<td width="50%" valign="top"><a href="https://github.com/chrysopoet/sandbox"><img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/sandbox.png" width="56" height="56" alt=""><br><strong>sandbox</strong></a><br>Run coding agents in isolation and review their changes.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/chrysopoet/filter"><img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/filter.png" width="56" height="56" alt=""><br><strong>filter</strong></a><br>Shorten build logs while keeping errors and tracebacks.</td>
<td width="50%" valign="top"><a href="https://github.com/chrysopoet/fit"><img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/fit.png" width="56" height="56" alt=""><br><strong>fit</strong></a><br>Estimate memory needs before loading a model.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/chrysopoet/eval"><img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/eval.png" width="56" height="56" alt=""><br><strong>eval</strong></a><br>Compare commands and models in repeatable trials.</td>
<td width="50%" valign="top"><a href="https://github.com/chrysopoet/proxy"><img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/proxy.png" width="56" height="56" alt=""><br><strong>proxy</strong></a><br>Control which services a sandbox can reach.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/chrysopoet/examples"><img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/examples.png" width="56" height="56" alt=""><br><strong>examples</strong></a><br>Try complete workflows built from these tools.</td>
<td width="50%" valign="top"><a href="https://github.com/chrysopoet/budget"><img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/budget.png" width="56" height="56" alt=""><br><strong>budget</strong></a><br>Share memory and disk limits across local jobs.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/chrysopoet/vm"><img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/vm.png" width="56" height="56" alt=""><br><strong>vm</strong></a><br>Run Linux processes in a virtual machine and save snapshots.</td>
<td width="50%" valign="top"><a href="https://github.com/chrysopoet/workspace"><img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/workspace.png" width="56" height="56" alt=""><br><strong>workspace</strong></a><br>Keep project data organized across tools.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/chrysopoet/proc"><img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/proc.png" width="56" height="56" alt=""><br><strong>proc</strong></a><br>Supervise process trees and measure memory use.</td>
<td width="50%" valign="top"><a href="https://github.com/chrysopoet/seal"><img src="https://raw.githubusercontent.com/chrysopoet/.github/main/profile/avatars/seal.png" width="56" height="56" alt=""><br><strong>seal</strong></a><br>Sign audit records and verify their history.</td>
</tr>
</table>

</details>

**Our projects** · [cr8ops](https://github.com/cr8ops) · [Apeiron Garden](https://github.com/apeiron-garden) · [Chrysopoet](https://github.com/chrysopoet) · [Materith](https://github.com/materith) · [Ordinith](https://github.com/ordinith)
