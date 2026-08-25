# Brief: Espanso Configuration & Expansion Interactive Reference Hub

**Goal**: Create an interactive, condensed reference hub and practice workbench for Espanso (v2+). The page acts as a cheat-sheet and practical playground for core configuration options (`default.yml`, app-specific configs, `filter_exec`, `filter_title`, `includes`/`excludes`), shell execution extensions, dynamic variables, and organizes/analyzes the user's existing match directory (~800 snippets).

**Why this matters**: Espanso configurations are often fragmented across community snippets and auto-generated agent matches. Understanding per-project expansions (`includes`/`extra_includes`), app-specific scoping, and shell execution unlocks massive efficiency while cleaning up messy match configurations.

**Audience**: Espanso power users and developer productivity enthusiasts needing a quick, interactive reference for options, shell expansions, dynamic variables, and match management.

**Archetype**: Learning & Info Triage Hybrid Artifact

**Key Sections**:
1. **Interactive Config Matrix**: Comprehensive breakdown of global options (`default.yml`), match-level flags, and app-specific filters (`filter_exec`, `filter_title`).
2. **Per-Project & App Scoping Lab**: Visual diagram & interactive toggle showing how `default.yml`, `config/<app>.yml`, `extra_includes`, `includes`, and `extra_excludes` resolve match priorities.
3. **Shell Execution & Extension Sandbox**: Deep-dive into shell variables, `cmd`, `shell` parameters (bash/zsh/wsl/powershell), `trim`, `debug`, `choice`, `form`, and `date` extensions with live code generator.
4. **User Snippet Audit & Inspector**: Filterable, searchable index of the user's uploaded Espanso match files (~800 triggers) categorized by file, variable usage, and shell extensions.
5. **Interactive Yaml Builder & Practice Drills**: Hands-on simulator for testing replacement rules, regex triggers, backspace undo, and custom config file generation.

**Constraints**: Single-file `index.html`, fully offline, zero external dependencies, dark mode support, interaction budget <16ms.
