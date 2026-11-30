# AGENTS.md — AI Coding Agent Guidelines (`qozara.github.io`)

This document defines operational guidelines and verification invariants for AI coding agents working on **`qozara.github.io`**.

---

## Critical Repository Invariants (Do Not Break)

1. **Static Site Simplicity, Security & Accessibility**:
   - Keep `index.html`, `privacy.html`, `tos.html`, `legal/`, and `data/` dependency-free and compliant with WCAG 2.2 semantics, dark mode support, and responsive layouts.
   - Never inject untrusted HTML or leak private tokens/credentials.

2. **GitFlow Branching & Protected `main` Policy**:
   - Never commit or push directly to `main`; use `feature/<name>`, `fix/<name>`, `refactor/<name>`, or `chore/<name>` and open a Pull Request.

3. **Zero Workstation Path / Artifact Leakage**:
   - Never commit `.DS_Store`, `.env*`, or absolute local workstation paths (OS user home directories or `file:///`).

---

## Verification Command Registry

```bash
# Deterministic SDLC quality gates (branch, path/artifact leaks, gitleaks, semgrep)
~/.config/agent-harness/core/scripts/verify-gates.sh "$(pwd)"
```

---

## Key File Map

| Component | File Path |
| :--- | :--- |
| Landing Page & Legal Pages | `index.html`, `privacy.html`, `tos.html`, `legal/` |
| Dynamic Project & Feed Data | `data/` |
| Custom Domain CNAME | `CNAME` |
