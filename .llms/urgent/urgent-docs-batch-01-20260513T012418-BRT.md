# Urgent Docs Batch 01

- Worker: urgent-docs-batch-01
- Repo: /home/guilherme/brainstorm/brasa-skills-cli
- Timestamp: 20260513T012418-BRT
- Escopo: leitura segura de README/manifests raiz, diretorios top-level e git status.

## Achados objetivos

- Diretorios top-level: .git, .github, .llms, .pnpm-store, catalog, dist, docs, scripts, src, tests
- Arquivos seguros lidos na raiz: package.json, README.md
- package.json:
  - package name: @brasalabs/skills
  - version: 0.2.0
  - module type: module
  - scripts: build, typecheck, lint, test, start, pack:dry-run, pack:check, check:br-integration, check, check:release, release:pack, release:dry-run, release:publish
  - dependencies (3): adm-zip, commander, zod
  - devDependencies (6): @biomejs/biome, @types/adm-zip, @types/node, tsx, typescript, vitest
- README.md:
  - README title: brasa-skills-cli
  - README headings: brasa-skills-cli; Usage; Destination Flags; Commands; `brasa-skills install`; `brasa-skills add`; Validation commands; Marketplace Files; Install Files; Development
  - README operational hints: # brasa-skills-cli | `brasa-skills-cli` publishes the `@brasalabs/skills` package and the `brasa-skills` binary. | It installs and updates Codex/Agents skills from BrasaLabs skill repositories using `.llms/skills.marketplace.json` manifests. | ## Usage | brasa-skills install --repo brasalabs6/skills-for-planning | br skills install --repo brasalabs6/skills-for-planning | brasa-skills install --repo brasalabs6/skills-for-planning --skill create-changes-plan | brasa-skills install --repo brasalabs6/skills-for-git --skill github-projects --global --agents | brasa-skills install --project | brasa-skills install --skills .llms/skills.json

## Git status

```text
git status unavailable: spawnSync git EPERM
```

## Riscos especificos

- Nenhum risco especifico forte identificado com os sinais seguros permitidos.

## Proximas acoes

- Confirmar comandos reais em package.json com mantenedor/CI antes de executar instalacao ou testes.
- Mapear suite de testes existente a partir dos diretorios top-level quando houver autorizacao para leitura profunda.

## Limitacoes

- Nao foram lidos arquivos `.env*`, keys, tokens, auth.json, cookies, .netrc, .ssh, vaults, credenciais ou dumps.
- Nao houve leitura profunda de codigo, subdiretorios, historico Git, issues, CI remoto ou documentacao ja criada por outros agentes.
- Nao foram executados testes, builds, instalacoes, containers ou comandos que possam depender de segredos.
- Este relatorio e um snapshot operacional rapido baseado apenas nos sinais seguros permitidos pelo orchestrator.
