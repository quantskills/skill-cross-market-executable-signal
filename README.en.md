[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **Duzey** · Program: Cohort 4 (LSY-04) (`LSY04-Q12`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# Cross-Market Executable Signal Alignment Skill

A timestamp-disciplined cross-market research tool that tests whether overseas market information (e.g., foreign crude oil) adds executable value to domestic commodity decisions once publication availability times, FX alignment, and domestic tradable sessions are enforced. Compares domestic-only baselines against foreign-augmented signals with lag baselines and misalignment placebos.

## Key Highlights

- Enforces strict information-availability timestamps so after-the-fact daily bars cannot leak into earlier domestic sessions.
- Integrates FX alignment, lag baselines, misalignment placebos, and out-of-sample attribution with full per-decision audit trails.
- Ships with a runnable synthetic example (`examples/synthetic/`) and formal data contract (`references/data-contract.md`).

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Top-Level Files & Directories

- `examples/`
- `references/`
- `scripts/`
- `templates/`
- `tests/`
- `.gitattributes`
- `.gitignore`
- `LICENSE`
- `pyproject.toml`
- `README.en.md`
- `README.md`
- `requirements.txt`
- `SKILL.md`
- `start.py`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: Authorized foreign market events, FX series, and domestic tradable session bars provided by the caller (synthetic test fixtures included in `examples/synthetic/`).
- **Assumptions**: Availability timestamps accurately reflect when overseas prices and FX rates become observable prior to domestic order placement.
- **Parameters**: Lag cutoffs, FX matching tolerances, domestic session calendars, transaction cost rates, and OOS split boundaries.
- **Limitations**: Historical research tool only; does not connect to live broker feeds, estimate real-time order-book queue priority, or trade overnight gaps.
- **Risk Boundary**: Cross-market relationships break down during holiday closures, limit-locked sessions, or FX regime shifts; positive backtests do not ensure live fillability.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **Duzey** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).
