# Installazione di agency-agents su Windows

Progetto: <https://github.com/msitarzewski/agency-agents>
Raccolta di agenti AI specializzati, installati per Claude Code come file `.md` in `~/.claude/agents/`.

## Requisiti verificati

| Requisito | Esito |
|---|---|
| Git | 2.55.0 (presente) |
| Python | 3.15.2 (presente) |
| Claude Code | non presente, poi installato (2.1.334) |
| PowerShell | serve la versione a 64 bit, non "(x86)" |

## Passaggi eseguiti

1. **Installare Claude Code** da PowerShell a 64 bit (senza "(x86)").
   L'installer rifiuta i 32 bit anche su Windows a 64 bit.

   ```powershell
   [Environment]::Is64BitProcess   # deve dare True
   irm https://claude.ai/install.ps1 | iex
   ```

2. **Aggiungere Claude Code al PATH utente**, poi chiudere e riaprire il terminale.

   ```powershell
   [Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path","User") + ";$env:USERPROFILE\.local\bin", "User")
   claude --version
   ```

3. **Clonare il progetto** (in Git Bash, un comando alla volta).

   ```bash
   cd ~
   git clone --depth 1 https://github.com/msitarzewski/agency-agents.git
   cd agency-agents
   ```

4. **Prova a vuoto**, che non scrive nulla.

   ```bash
   ./scripts/install.sh --tool claude-code --division design,marketing --dry-run
   ```

   Esito: `Agents: 47`.

5. **Installazione vera.**

   ```bash
   ./scripts/install.sh --tool claude-code --division design,marketing --no-interactive
   ```

   Esito: `Claude Code: 47 agents -> ~/.claude/agents`.

6. **Verifica.**

   ```bash
   ls ~/.claude/agents | wc -l   # 54 = 7 già presenti + 47 nuovi
   ```

## Controllo dei doppioni

Erano già presenti 7 agenti, provenienti dallo stesso progetto:

- `agentic-identity-trust`
- `automation-governance-architect`
- `engineering-autonomous-optimization-architect`
- `engineering-multi-agent-systems-architect`
- `engineering-rag-pipeline-engineer`
- `engineering-voice-ai-integration-engineer`
- `specialized-workflow-architect`

Quattro di questi (`engineering-*`) sarebbero stati sovrascritti installando la divisione
`engineering`, quindi sono state installate solo `design` e `marketing`: nessun doppione,
i 7 originali sono rimasti intatti.

Altre sovrapposizioni di funzione, non di nome, con skill e agenti già disponibili
(web/mobile developer, code review, architettura backend, SEO, documentazione): i nomi sono
diversi (i plugin hanno un prefisso) e non entrano in conflitto.

## Come si usa

1. Avviare `claude` dal terminale (al primo avvio si accede con il proprio account).
2. Scrivere `/agents` per vedere l'elenco. Se mancano, riaprire Claude Code.
3. Chiamare un agente per nome nella richiesta.

Primo esempio:

> Activate UI Designer mode and propose a color palette and type scale for a landing page about a coffee shop.

Altri esempi:

- *Activate SEO Specialist and audit this page's title and headings.*
- *Activate Social Media Strategist and plan one week of posts for a bakery.*

## Aggiungere altri agenti

```bash
./scripts/install.sh --list teams                                  # elenco divisioni
./scripts/install.sh --tool claude-code --agent frontend-developer --no-interactive
```

Prima di installare una divisione intera, controllare con `--dry-run` e con
`ls ~/.claude/agents` che non sovrascriva file personalizzati.
