# DevCente — Dev Environment Manager

## Stack
Tauri v2 (Rust backend) + React/TypeScript (frontend) + systemd user services + Tailwind CSS.

## Architecture
- `src-tauri/src/commands/` — Tauri IPC handlers (projects, services, monitoring, config)
- `src-tauri/src/core/` — Business logic: systemd_manager, proc_monitor, project_discovery, conflict_detector, resource_guard
- `src-tauri/src/models/` — Data structs: Project, Service, ResourceUsage
- `src/components/` — React UI: Dashboard, ResourceMonitor, Config, Tray
- `src/hooks/` — Tauri invoke/listen wrappers: useProjects, useResourceMonitor, useSystemd
- Generated files: `~/.config/systemd/user/devcente-*.service`

## Commands
```bash
cargo tauri dev          # Dev mode with hot reload
cargo tauri build        # Production build (.deb)
cargo test               # Rust unit tests
npm test                 # React tests (vitest)
cargo clippy             # Rust linting
```

## Principles
SOLID + DRY + KISS + YAGNI. Patterns: Repository (project configs), Observer (resource events), Strategy (service type handlers).

## Key Rules
- Process lifecycle via systemd user services ONLY — never spawn child processes directly
- Resource monitoring via /proc filesystem + `procfs` crate — never shell out to ps/top
- Check port availability (ss -tlnp) before every service start
- cgroups v2 limits enforced via systemd MemoryMax/CPUQuota directives
- All Tauri commands return `Result<T, DevcenteError>` — no unwrap in command handlers
- Service files are idempotent: regenerate + daemon-reload on every start
- Resource guard: warn >80% total RAM, block >90%

## Config Format
Each managed project declares `~/Workspace/{project}/.devcente.yaml` with: services, ports, env vars, resource limits, and profiles. Auto-detection as fallback when no descriptor exists.

## Testing
- Rust: `#[cfg(test)] mod tests` in each module, `mockall` for systemd/proc mocking
- React: vitest + @testing-library/react, AAA pattern (Arrange-Act-Assert)

## Autonomy
- **NEVER compile** (`cargo build`) unless explicitly asked
- **NEVER commit** (`git commit`) unless explicitly asked
- **NEVER run destructive systemd commands** (stop/disable system services) without confirmation
