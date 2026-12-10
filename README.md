# devkit

**Developer tool maps, cheatsheets, and reusable templates.**

Explore tools by purpose, discover their relationships, and find practical command references.

## Explore

- [Interactive Devkit](https://clang-engineer.github.io/devkit/)
- [Cheatsheets](reference/cheatsheets/README.md)
- [Tool ecosystem map](reference/tool-ecosystem.md)
- [Terminal explorer (cmdtreemap)](cmdtreemap/README.md)
- [Reusable templates](templates/README.md)

## Developer ecosystems

A high-level map of complementary tool families, with representative projects.
These are conceptual groupings, not an exhaustive inventory or installation list.
The same project may serve multiple roles; the catalog remains the source of truth for interactive classifications.

```text
AI Agent Ecosystem
├── Core
│   ├── LLM                    Claude, GPT, Gemini
│   └── Agent Runtime          Pi, OMP, OpenCode, Codex
├── Harness / Extensions
│   ├── Rules & Prompts        AGENTS.md, Ponytail
│   ├── Skills                 Impeccable, Superpowers, OpenSpec skills
│   ├── Tools                  RTK, Graphify, agent-browser
│   ├── MCP                    Context7, Serena
│   ├── Hooks & Plugins        Pi extensions, OpenCode plugins
│   └── Memory & Context       codebase-memory-mcp, Headroom
├── Bundles                    ECC, oh-my-opencode
└── Orchestration              workmux, Orca

Terminal Ecosystem
├── Terminal Emulators         Ghostty, Kitty, Alacritty
├── Shells                     Fish, Zsh, Bash, Nushell
├── Shell Prompts              Starship, Oh My Posh
├── Terminal Multiplexers      tmux, Zellij, Herdr
├── Shell Plugins              fzf.fish, zsh-autosuggestions
├── Search & Navigation        fzf, fd, ripgrep, zoxide
├── File Managers              Yazi, Ranger
├── Text Processing            awk, sed, jq
├── Command History            Atuin
└── Command References         tldr, Navi

Editor Ecosystem
├── Editors                    Vim, Neovim, Helix, VS Code
├── Language Servers           clangd, rust-analyzer, gopls
├── Syntax Parsers             Tree-sitter
├── Debug Adapters             debugpy, codelldb
├── Plugins                    Telescope, nvim-dap
├── Formatting                 Prettier, StyLua
├── AI Assistants              Copilot, CodeCompanion.nvim
└── Distributions              LazyVim, AstroNvim, NvChad

Software Development Ecosystem
├── Languages & Compilers      Go, Rust, GCC, LLVM
├── Build Systems              Make, CMake, Gradle
├── Testing                    pytest, JUnit
├── Code Quality               Ruff, ESLint, SonarQube
└── Debugging                  GDB, LLDB, Delve

Version Control & Collaboration Ecosystem
├── Version Control            Git, Jujutsu, Mercurial
├── Git Clients                lazygit, GitHub CLI
├── Diff & Merge               delta, difftastic, Meld
├── Repository Platforms       GitHub, GitLab, Forgejo
└── Code Review                Gerrit, reviewdog

Container Ecosystem
├── Container Runtimes         containerd, CRI-O, runc
├── Image Builders             BuildKit, Buildah
├── Registries                 Harbor, Distribution
├── Orchestration              Kubernetes, Docker Compose
├── Management Tools           Docker CLI, lazydocker, k9s
├── Networking                 Cilium, Calico
├── Storage                    Rook, Longhorn
└── Security & Analysis        Trivy, dive

Developer Environment Ecosystem
├── Package Managers           Homebrew, Scoop, apt
├── Runtime Managers           mise, asdf
├── Dotfile Managers           chezmoi, GNU Stow
├── Task Runners               just, Task
├── Environment Managers       direnv, Devbox
└── Secrets Managers           sops, Infisical

Desktop & Workspace Ecosystem
├── Window Managers            i3, Sway, AeroSpace
├── Launchers                  Raycast, Tinycast
├── Desktop Automation         Hammerspoon, AutoHotkey
├── System Monitoring          btop, Glances
└── Theme Management           Tinted Theming

Network & API Ecosystem
├── HTTP Clients               curl, HTTPie, Bruno
├── Network Diagnostics        mtr, Wireshark
├── Remote Access              OpenSSH, Mosh, xxh
├── Network Proxies             Nginx, Caddy, Traefik
└── API & Load Testing         k6, Newman

Infrastructure & Delivery Ecosystem
├── Infrastructure as Code     Terraform, OpenTofu
├── Configuration Management   Ansible, Puppet
├── CI/CD                      GitHub Actions, Jenkins
├── GitOps                     Argo CD, Flux
└── Deployment & Packaging      Coolify, Helm

Data Ecosystem
├── Databases                  PostgreSQL, DuckDB, SQLite
├── Search Engines             Elasticsearch, OpenSearch
├── Data Processing            Spark, Polars
├── Data Integration           Airbyte, Logstash
├── Database Clients           Harlequin, DBeaver
├── Messaging & Streaming      Kafka, NATS
├── Workflow Orchestration     Airflow, Dagster
└── Visualization              Superset, Metabase

Observability Ecosystem
├── Metrics                    Prometheus
├── Logs                       Loki, Elasticsearch
├── Traces                     Jaeger, Tempo
├── Collectors                 OpenTelemetry Collector, Fluent Bit
├── Visualization              Grafana, Kibana
└── Alerting                   Alertmanager
```

LLMs, specifications, and interfaces appear where they explain the ecosystem,
even when they are not standalone tools tracked by the catalog.
Agent-specific integrations are classified by primary purpose, not merely by
whether they expose MCP, a CLI, or a plugin. Security is a cross-cutting
concern spanning development, infrastructure, data, and operations.

See the [tool ecosystem map](reference/tool-ecosystem.md) for extension
relationships and [Radar](https://clang-engineer.github.io/radar/) for trends.

## How it works

```text
reference/catalog.json
    ├── reference-explorer (Web)
    └── cmdtreemap (Go TUI)
```

The catalog owns tool classifications, relationships, and document links. The web UI is maintained separately in [reference-explorer](https://github.com/clang-engineer/reference-explorer).

## Repository layout

| Path | Purpose |
|---|---|
| `reference/catalog.json` | Canonical tool taxonomy, relationships and document links |
| `reference/cheatsheets/` | Detailed command references |
| `cmdtreemap/` | Go terminal explorer |
| `templates/` | Reusable project and shell templates |

Run `make test` for catalog and Go tests, `make test-cli` for the TUI, and `make prepare` to refresh the embedded catalog.

## Contributing

- [Catalog and development guide](docs/catalog.md)
- [Cheatsheet writing guidelines](reference/CHEATSHEET_GUIDELINES.md)
