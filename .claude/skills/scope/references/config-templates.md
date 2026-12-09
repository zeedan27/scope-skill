# Configuration Templates

Use these reference templates for configuring security postures, agent hooks, secret screening, and UI constraints across Antigravity and Claude Code environments.

---

## 1. Global Agent Permissions
File path: `~/.gemini/antigravity-cli/settings.json` (or platform equivalent)

```json
{
  "agentMode": "auto",
  "enableTerminalSandbox": true,
  "allowNonWorkspaceAccess": false,
  "permissions": {
    "allow": [
      "command(git status)",
      "command(git diff)",
      "command(git log)",
      "command(regex:npm run (build|lint|test|typecheck|check|check:fast))",
      "execute_url(localhost)"
    ],
    "deny": [
      "command(rm -rf)",
      "command(sudo)",
      "command(regex:curl .*)",
      "command(regex:.*(terraform destroy|pulumi destroy|railway delete|fly apps destroy).*)",
      "command(regex:git add (-A|--all|\\.))",
      "command(regex:git push .*(--force|-f).*)",
      "command(regex:git reset --hard.*)",
      "command(regex:git clean -f.*)",
      "read_file(.env)",
      "read_file(.env.local)",
      "write_file(.env)",
      "write_file(.git/)",
      "write_file(/Users/*/.ssh)",
      "write_file(C:\\Users\\*\\.ssh)",
      "mcp(cloud-run/deploy-local-folder)"
    ],
    "ask": [
      "unsandboxed(*)",
      "command(git push)",
      "command(regex:npm (install|i) .*)",
      "command(regex:(vercel|railway|wrangler|render|fly|gcloud|terraform|pulumi) .*)",
      "mcp(render/approve_blueprint)",
      "mcp(arcjet/promote-rule)",
      "edit_file(tsconfig.json)",
      "edit_file(eslint.config.*)",
      "edit_file(biome.json)",
      "edit_file(ruff.toml)",
      "edit_file(pyproject.toml)"
    ]
  }
}
```

*Key Rule:* `Deny` rules strictly override `Ask` rules (both Unix and Windows `.ssh` paths are denied). Follow the Deploy Rule (`references/skills-and-safety.md`, Section 1): deploy only committed code, through Git (the platform's Git integration or CI) or the platform's own CLI with the user's approval. Before any CLI deploy: `git status` is clean, ignore files (`.gitignore` and the platform's ignore file) are verified to exclude secrets, and staging or preview comes first. Never use tools that upload a local folder or file contents as tool arguments (for example `deploy-to-vercel`, `cloud-run/deploy-local-folder`, or inline MCP file deploys). Keep `cloud-run/deploy-local-folder` in `deny`.

---

## 2. Project Hooks & Canonical `check` Script
File path: `<project>/.agents/hooks.json`

Pair a `PreToolUse` `config-protection` guard with a `Stop`-time `typecheck-at-stop` hook:
- **`config-protection` (`PreToolUse`):** Allows creating a brand-new linter, formatter, or typecheck config when initializing a project, but mechanically blocks editing an **already-existing** protected config (`eslint.config.*`, `.eslintrc*`, `biome.json*`, `.prettierrc*`, `prettier.config.*`, `tsconfig.json`, `ruff.toml`, `.ruff.toml`) so agents fix source code rather than weakening checks (owner approval required for legitimate config edits). Fails open with a `stderr` diagnostic on malformed JSON payloads.
- **`typecheck-at-stop` (`Stop`):** Runs typechecks and linters upon task completion rather than after individual edits to avoid false stops during multi-file refactoring (projects with `check:fast` run `npm run -s check:fast`). In Antigravity, `Stop` uses a **flat** handler array (unlike Claude Code `.claude/settings.json`, which wraps `Stop` handlers in `[{"hooks": [...]}]`) and requires JSON `{"decision": "continue", "reason": "..."}` on `stdout` to trigger self-healing continuation when checks fail. Require hook commands to be quoted and avoid bare `.sh` scripts so hooks run reliably on Windows and Unix:

```json
{
  "config-protection": {
    "enabled": true,
    "PreToolUse": [
      {
        "matcher": "edit_file|write_file|replace_file_content|multi_replace_file_content|write_to_file|Edit|MultiEdit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"node\" -e \"const fs=require('fs'),p=require('path');let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>{try{const j=JSON.parse(d||'{}'),a=(j.toolCall&&j.toolCall.args)||j.tool_input||{},f=a.Path||a.TargetFile||a.file_path||a.path||'';const b=p.basename(String(f)).toLowerCase(),g=new Set(['eslint.config.js','eslint.config.mjs','eslint.config.cjs','eslint.config.ts','.eslintrc','.eslintrc.json','.eslintrc.js','biome.json','biome.jsonc','.prettierrc','.prettierrc.json','prettier.config.js','prettier.config.mjs','tsconfig.json','ruff.toml','.ruff.toml']);let ex=false;if(f&&g.has(b)){try{fs.lstatSync(p.resolve(j.cwd||'..',String(f)));ex=true;}catch{}}process.stdout.write(JSON.stringify(ex?{decision:'deny',reason:'BLOCKED: '+b+' is protected (Guard the Bar). Fix source code instead of weakening config, or ask the user first.'}:{decision:'allow'}));}catch(e){process.stderr.write('[config-protection] '+e.message+'\\n');process.stdout.write('{}');}});\"",
            "timeout": 15
          }
        ]
      }
    ]
  },
  "typecheck-at-stop": {
    "enabled": true,
    "Stop": [
      {
        "type": "command",
        "command": "\"node\" -e \"const fs=require('fs'),p=require('path'),cp=require('child_process');let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>{try{const j=JSON.parse(d||'{}');if(j.continuationActive||(j.terminationReason&&j.terminationReason!=='NO_TOOL_CALL')){process.stdout.write(JSON.stringify({decision:'stop'}));return;}const r=j.cwd||p.resolve('..'),pj=p.join(r,'package.json');let c='';if(fs.existsSync(pj)){const s=(JSON.parse(fs.readFileSync(pj,'utf8')).scripts)||{};if(s['check:fast'])c='npm run -s check:fast';}if(!c&&fs.existsSync(p.join(r,'tsconfig.json')))c='npx tsc --noEmit';if(c){try{cp.execSync(c,{cwd:r,stdio:'pipe',encoding:'utf8'});}catch(ce){const m=((ce.stdout||'')+'\\n'+(ce.stderr||ce.message||'')).trim().slice(0,1500);process.stdout.write(JSON.stringify({decision:'continue',reason:'typecheck-at-stop failed:\\n'+m}));return;}}process.stdout.write(JSON.stringify({decision:'stop'}));}catch(e){process.stderr.write('[typecheck-at-stop] '+e.message+'\\n');process.stdout.write(JSON.stringify({decision:'stop'}));}});\"",
        "timeout": 60
      }
    ]
  }
}
```

Standardize one `check` entrypoint in `package.json` (ordered fast-to-slow) so local hooks (`check:fast`) and required CI (`check`) never drift:

```json
{
  "scripts": {
    "check:fast": "prettier --check . && eslint . && tsc --noEmit",
    "check": "npm run check:fast && npm test && npm run build"
  }
}
```

---

## 3. Secret Scanning & Required CI Configuration
Enforce secret detection and the canonical `check` gate locally and in CI pipelines. Pin third-party GitHub Actions by full 40-character commit SHA (let Dependabot/Renovate bump pins) and keep `permissions: contents: read` at the workflow root:

```yaml
name: Check & Secret Scan
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
concurrency:
  group: check-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4
      - run: npm ci && npm run check
  gitleaks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4
        with:
          fetch-depth: 0
      - uses: gitleaks/gitleaks-action@ff98106e4c7b2bc287b24eaf42907196329070c7 # v2
```

---

## 4. MCP Server Configurations
Every server here must appear in the MCP inventory in `references/skills-and-safety.md` (Section 3). `npx`, `uvx`, `go install`, and Docker images must use exact pinned versions, never `@latest` or an untagged image. The exception is remote HTTP MCP servers (for example `context7`), which cannot be version-pinned. For those: use only the official vendor endpoint, put no keys in the committed workspace config, and restrict tools with `enabledTools`/`disabledTools` where possible.

### Global Config (Private Keys Allowed)
File path: `~/.gemini/config/mcp_config.json`
```json
{
  "mcpServers": {
    "context7": {
      "serverUrl": "https://mcp.context7.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_PRIVATE_TOKEN" }
    }
  }
}
```

### Workspace Config (Committed to Repository — Zero Keys Allowed)
File path: `<project>/.agents/mcp_config.json`
```json
{
  "mcpServers": {
    "context7": {
      "serverUrl": "https://mcp.context7.com/mcp"
    },
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@0.0.30"],
      "disabledTools": ["browser_run_code_unsafe"],
      "timeoutSeconds": 120
    }
  }
}
```

---

## 5. UI Rule Specification
File path: `<project>/.agents/rules/ui-components.md`

This rule is not shipped with the skill. Create it during Phase 2 for UI projects (Phase 2 verifies its `trigger:` frontmatter).

```markdown
---
trigger: glob
globs: "src/components/**/*.tsx, src/app/**/*.tsx"
description: Visual standards, accessibility, and design-token adherence for UI components.
---

# UI Component Standards
- Prevent generic styling patterns (e.g. unprompted dark purple gradients, generic 3-card features, all-caps pill labels).
- Ensure every interactive element exposes a `:focus-visible` ring, handles keyboard events, and provides ARIA labels.
- Map all component styles directly to CSS variables from `DESIGN.md`. Never introduce unvetted hardcoded hex colors.
```

---

## 6. Standard `.gitignore` Additions
Ensure every S.C.O.P.E. project excludes secrets, scratch environments, and ephemeral traces:

```gitignore
# Environment & Secrets
.env
.env.*
!.env.example

# Build & Dependencies
node_modules/
dist/
.next/

# Intermediates & Recon
.tmp/
.taste-skill/
*.har
cookies.json

# Worktrees
.worktrees/
```
