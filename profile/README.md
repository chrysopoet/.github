![Chrysopoet — The art of transmutation.](https://raw.githubusercontent.com/chrysopoet/.github/main/profile/banner.svg)

## Building blocks for local AI

We build small, composable Rust building blocks from which developers create local AI solutions on the hardware they already own.

Running an AI agent or local model well takes more than weights. Untrusted code needs hardware isolation without draining RAM, credentials must stay outside the sandbox, prompts need focused evidence, and performance claims need reproducible measurement.

We design each capability as an independent, testable component with a narrow interface:

- **Isolated execution.** Run agent commands offline in a hardware-isolated Linux process VM with copy-on-write diffs, bash-level rewind, and fast session forks.
- **Controlled boundaries.** Enforce outbound allowlists and substitute secrets outside the sandbox, with signed audit records of what ran.
- **Hardware fit and measurement.** Estimate memory and cache fit before loading models, coordinate shared machine limits, and compare runs with exact statistics.
- **Focused context and agent loops.** Cut noisy command output while preserving diagnostics, and compose verified coding-agent workflows.

---

**Our projects** · [cr8ops](https://github.com/cr8ops) · [Apeiron Garden](https://github.com/apeiron-garden) · [Chrysopoet](https://github.com/chrysopoet) · [Materith](https://github.com/materith) · [Ordinith](https://github.com/ordinith)
