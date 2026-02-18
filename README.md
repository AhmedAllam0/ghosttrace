<div align="center">

# 👻 GhostTrace

### See what your AI agent *almost* did.

Record AI agent decisions — including **Phantom Branches**:
the actions your agent considered but rejected.

<p align="center">
  <a href="https://github.com/AhmedAllam0/ghosttrace/stargazers">
    <img src="https://img.shields.io/github/stars/AhmedAllam0/ghosttrace?style=for-the-badge&logo=github&color=yellow" alt="Stars" />
  </a>
  <a href="https://pypi.org/project/ghosttrace/">
    <img src="https://img.shields.io/pypi/v/ghosttrace?style=for-the-badge&logo=pypi&color=blue" alt="PyPI Version" />
  </a>
  <a href="https://github.com/AhmedAllam0/ghosttrace">
    <img src="https://img.shields.io/badge/python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  </a>
  <a href="https://github.com/AhmedAllam0/ghosttrace/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/AhmedAllam0/ghosttrace?style=for-the-badge&color=green" alt="License" />
  </a>
</p>

</div>

---

## The Problem

Your AI agent made a bad call. But you only see *what it did* — never *what it almost did*. The reasoning behind rejected alternatives is lost forever.

**GhostTrace fixes that.**

---

## What is GhostTrace?

| What you get today | What GhostTrace adds |
|---|---|
| ✅ Agent took action X | ✅ Agent took action X |
| ❌ Nothing else | 👻 Agent **rejected** action Y because... |
| | 👻 Agent **rejected** action Z because... |
| | 📄 Full trace saved to `.ghost.json` |

Think of it as **`git log` for your agent's brain** — including the commits it decided *not* to make.

---

## Installation

```bash
pip install ghosttrace
```

---

## Quick Start

```bash
# Record an agent run
ghosttrace record

# Replay chosen actions only
ghosttrace replay gt_abc123.ghost.json

# Replay WITH phantom branches 👻
ghosttrace replay gt_abc123.ghost.json --show-phantoms
```

---

## What Are Phantom Branches?

At every decision point, an AI agent evaluates multiple possible actions. It picks one. The rest disappear — unless you're running GhostTrace.

Each phantom branch records:
- **What** the agent considered doing
- **Why** it seemed like a good idea  
- **Why it was rejected** ← *this is the most valuable part*

---

## Roadmap

- [x] `.ghost.json` schema v0.1
- [x] `ghosttrace record`
- [x] `ghosttrace replay` with rich terminal UI
- [x] `--show-phantoms` flag
- [ ] LangChain / CrewAI / OpenAI Agents SDK hooks
- [ ] `ghosttrace diff` — compare two traces
- [ ] Assertion engine — `--must-reject "delete_database"`
- [ ] Web UI for trace exploration
- [ ] VS Code extension

---

## License

MIT

---

<div align="center">

*See what your AI agent almost did.* 👻

⭐ Star this repo if GhostTrace helped you!

</div>
