# Feasibility Review: gitagent Integration with OpenClaw-on-MSI-Claw-8

## Executive Summary

**gitagent** is a framework-agnostic, git-native standard for defining AI agents ("clone a repo, get an agent"). **OpenClaw-on-MSI-Claw-8** is a project to turn the MSI Claw 8 AI+ handheld into a dual-boot device running SteamOS + OpenClaw/Ollama AI assistant. Integration is **feasible and complementary** — gitagent can serve as the agent definition layer for OpenClaw running on the MSI Claw hardware.

---

## What gitagent Does

- **Portable agent definitions**: Define an agent once via `agent.yaml` + `SOUL.md`, deploy to 10+ frameworks (Claude Code, OpenAI, CrewAI, OpenClaw, Cursor, etc.)
- **Git-native**: Full version control, branching, PRs, and rollback for agent configurations
- **Built-in OpenClaw adapter** (`src/adapters/openclaw.ts`): Already exports to OpenClaw workspace format (`openclaw.json`, `AGENTS.md`, `SOUL.md`, `TOOLS.md`, skills)
- **Built-in OpenClaw runner** (`src/runners/openclaw.ts`): Spawns `openclaw agent --local` with auto-provisioned auth
- **Skills ecosystem**: Modular, reusable capabilities with a registry
- **Compliance features**: FINRA/SEC/Fed supervision, segregation of duties (more relevant for enterprise)

## What OpenClaw-on-MSI-Claw-8 Does

- Dual-boot setup: SteamOS (gaming) + Bazzite/Linux (AI assistant)
- Runs OpenClaw locally with Ollama for on-device inference
- Leverages the MSI Claw 8 AI+ NPU/GPU for local model execution
- Personal AI assistant on a handheld form factor

---

## Integration Points

### 1. Agent Definition Portability (High Value)
gitagent can standardize how agents are defined for the MSI Claw setup. Instead of manually configuring OpenClaw workspaces, users could:
```bash
gitagent init --template standard    # scaffold an agent
gitagent export -f openclaw          # export to OpenClaw format
gitagent run -a openclaw -p "hello"  # run directly
```
This means agent configs become portable — the same agent definition works on the MSI Claw (via OpenClaw + Ollama) AND on cloud services.

### 2. Ollama Model Mapping (Needs Work)
The current gitagent OpenClaw adapter maps models to `anthropic/` or `openai/` prefixes. For local Ollama usage on the MSI Claw, you'd need to support `ollama/` model mappings (e.g., `ollama/llama3`, `ollama/mistral`). This is a small change in `src/adapters/openclaw.ts:mapModelName()`.

### 3. Skills as Portable Plugins
gitagent's skill system (`skills/` directory with `SKILL.md` frontmatter) maps directly to OpenClaw skills. You could:
- Define MSI Claw-specific skills (hardware monitoring, power management, game launching)
- Share them via gitagent's registry
- Install them on any OpenClaw instance: `gitagent skills install <skill>`

### 4. Offline-First Considerations
The MSI Claw runs local inference. gitagent's git-native approach works well here:
- Agent definitions are local files (no cloud dependency)
- `gitagent validate` works offline
- Knowledge documents can be bundled in the repo
- Memory persistence via `memory/` directory works locally

---

## What Would Need to Change

| Area | Effort | Description |
|------|--------|-------------|
| Ollama model mapping | Small | Add `ollama/` prefix support in `mapModelName()` |
| Local-first runner | Medium | Modify OpenClaw runner to detect local Ollama vs cloud API |
| Hardware-aware skills | Medium | Create MSI Claw-specific skill templates (NPU status, thermals, etc.) |
| Lightweight init template | Small | Add a `--template edge` for resource-constrained devices |
| Documentation | Small | Add setup guide for OpenClaw + gitagent on MSI Claw |

---

## Recommendation

**Yes, integrate gitagent into your OpenClaw-on-MSI-Claw-8 project.** The benefits:

1. **Already compatible**: gitagent has a working OpenClaw adapter and runner — it's not theoretical
2. **Portability**: Agents defined for the MSI Claw can also run on cloud when needed (and vice versa)
3. **Version control**: Track agent personality/skill changes with git history
4. **Skill reuse**: Tap into the broader OpenClaw skills ecosystem via gitagent's registry
5. **Low overhead**: gitagent is a CLI tool (Node.js), lightweight enough for the MSI Claw

**Suggested approach**: Add gitagent as a dependency in your OpenClaw-on-MSI-Claw-8 setup scripts, include a default `agent.yaml` + `SOUL.md` tailored for handheld AI assistant use, and use `gitagent run -a openclaw` as the agent launch command.
