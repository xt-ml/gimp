---
title: "Agent Memory"
created: "1970-01-01T00:00:00Z"
updated: "1970-01-01T00:00:00Z"
slug: "agent-memory"
---

## Memory

## GIMP Agent Guidance

- **Tools**: `vm_status`, `x11_*` (GUI), `terminal_read` / `terminal_send` (Alpine VM shell).
- **Files**: `/home/user` (workspace), `/home/user/drops` (dropped/imported files).
- **GUI vs. CLI**: Use `x11_*` for interactive painting/editing; use `gimp-console` (via `terminal_send` with `press_enter: true`) for headless batch scripts or conversions.
- **Headless CLI examples (GIMP 3)**:
  - Python-Fu: `gimp-console --batch-interpreter=python-fu-eval -b 'from gi.repository import Gimp; print(Gimp.version())' --quit`
  - Script-Fu: `gimp-console -b '(gimp-message "ok")' --quit`
