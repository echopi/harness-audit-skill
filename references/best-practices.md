# AI Coding Infrastructure Best Practices

> Practices distilled from Claude Code / similar AI-assisted development setups. Apply them when optimizing `.claude/` configuration for any project.

## 1. Core principles

### 1.1 Only write what the AI doesn't know

The AI already understands programming-language syntax, common design patterns, and standard-library usage. Write only project-specific knowledge:

- Project-specific naming conventions (e.g. your private API prefix)
- Project-specific traps (e.g. calling `init` through `NSInvocation` causes UAF in your runtime)
- Project-specific toolchains (e.g. your custom build command)
- Architecture decisions Claude could not guess (e.g. the SDK avoids global swizzling; the app registers hooks explicitly)

**Anti-pattern**: "Use HTTPS", "avoid memory leaks", "read the file first to understand existing code" — these are common knowledge.

### 1.2 Ask "is this worth the tokens?"

`CLAUDE.md` and Always On rules load on every conversation. One useless line × 1000 conversations = waste.

| Type | Cost | Guideline |
|---|---|---|
| CLAUDE.md | loaded every conversation | project-map information only |
| Always On rule | loaded every conversation | aim for zero; use `paths` instead |
| paths rule | loaded on match | keep around 50–60 lines |
| Skill body | loaded on trigger | >200 lines: consider moving parts to `references/` |
| references/ | loaded on demand | no hard limit |

### 1.3 Single source of truth, no duplication

Define each piece of knowledge once. Reference it everywhere else.

**Anti-pattern**: commit format lives both in a `commit-convention` rule and a `commit` skill → update one, forget the other.
**Good pattern**: `commit-convention` lives as the skill's `references/`, the skill references it.

**Scope**: this rule targets **content duplication** (same guideline/example copied in two places). **Filesystem mirroring** (e.g. `.claude/skills/`, `.codex/skills/`, `.qoder/skills/` mounting the same upstream content) is handled by your package manager's "re-install overwrite" mechanism and is out of scope for this audit.

## 2. CLAUDE.md design

### What belongs
- One-sentence project description
- Glossary of project-specific terms the AI cannot infer
- Common command entry points (link to detailed docs, don't expand)
- Quick map: code directory → module/function
- Project-specific coding notes and traps
- Skills index

### What does not belong
- Generic programming knowledge (performance guidelines, security basics)
- Full command examples (put them in `docs/`)
- Configuration file inventories (AI can discover via the filesystem)
- Manual rule indexes (rules load automatically via `paths`)
- Duplicated information

### Compression tips
- Keep "project overview" to 1–2 lines, not a heading + list
- Glossary: only terms that truly need explanation ("rn = React Native" does not)
- Common commands: `See docs/manual/build.md`
- Remove empty columns in quick-map tables

## 3. Rules design

### Trigger priority

1. **paths trigger** (best) — auto-loads when matching files change, zero config
2. **description trigger** (on demand) — loads when the user's action matches the description
3. **Always On** (avoid) — costs context on every conversation; use rarely

### Size guidelines

| Lines | Assessment |
|---|---|
| < 30 | consider merging into another file or CLAUDE.md |
| 30–60 | ideal |
| 60–130 | acceptable, check for deletions |
| > 130 | trim or split into `references/` |

### Writing style

**Remove**:
- "Role" definitions (`You are an expert in X`) — use goal-driven wording instead
- "Not recommended" examples — the good example implies the bad one
- "FAQ / performance / tools" sections — generic knowledge
- "Referenced by" sections — metadata, not guidelines
- Links pointing to CLAUDE.md — it is already loaded

**Keep**:
- Naming conventions and formatting requirements
- One representative good example
- Project-specific caveats

### Avoid overly broad paths

```yaml
# Bad: matches third_party files
paths: ["**/*.h"]

# Good: matches project code only
paths: ["ios/**/*.h", "lib/**/*.h"]
```

Avoid overlapping paths that cause conflicting rules for the same file (e.g. `.h` triggering both C++ and ObjC guidelines).

## 4. Skills design

### Progressive loading (three layers)

```
skill-name/
├── SKILL.md          # loaded on trigger; core flow first; >200 lines → evaluate split
├── references/       # loaded on demand; no hard limit
│   ├── xxx.md        # spec definitions, pseudocode, etc.
│   └── ...
└── scripts/          # executed directly; not loaded as context
```

- `SKILL.md` holds core flow and intent only
- Pseudocode / detailed logic / specs move to `references/`
- Executable scripts go in `scripts/`

### Description should be "pushy"

The description is the only trigger mechanism. Make clear what it does and when it fires:

```yaml
# Bad: too vague
description: "Code commit assistant"

# Good: function first, trigger words embedded naturally
description: Smart commit helper that infers type and message from diff. Use when the user says commit, git commit, quick commit, etc.
```

### Help subcommand

Every commonly used skill should expose a `help` subcommand (`<skill> help`) that prints usage without performing actions.

### Don't duplicate rule content

Skills reference rules, not copy them. If a rule is merged into a skill, place it in `references/`.

### Output fencing (context flood prevention)

When a skill script or MCP tool may return output that exceeds byte budgets or contains very long lines, add a fence layer:

- Return only a **bounded preview** (by byte, not line count — long lines are also floods)
- Write full raw output to a `/tmp` receipt (unique filename: tool-name + timestamp + pid; state explicitly if not sanitized)
- Truncation must report `raw_total / returned / truncated` + receipt path; silent truncation is forbidden
- CLI scripts: machine-readable status line + receipt path + bounded summary
- MCP tools: structured envelope with `raw_total` / `truncated` fields

### Error contract (failure is a fix entry point)

A tool/script/hook error is not a dead end — it's the agent's next hop. Write the fix path into the error body itself; don't rely on external memory or docs. Failure output should include at least:

- **Failure reason**: one line, with the key error text
- **Next command**: a complete, copy-paste-ready invocation (to diagnose or retry)
- **Bypass switch**: if one exists, with its precondition; if none, don't write one — don't invent it
- **Receipt path**: where the full log / raw output is persisted
- **Owner** (optional): only needed for shared hooks/CI with multiple maintainers

A good shape: on failure, print an error summary + full output file path + a next-step hint. The error contract and output fencing are both contracts a tool owes the agent — fencing keeps output from flooding, the error contract keeps failures actionable.

## 5. Rule vs Skill responsibilities

| Dimension | Rule | Skill |
|---|---|---|
| Trigger | paths auto / description match | user explicitly invokes |
| Content | coding conventions, style | workflow, automation |
| Interaction | none (silent context) | yes (guides user, produces result) |
| Sharing | reusable by multiple skills | self-contained |

**Merge signal**: when a rule is used by only one skill, merge it into that skill's `references/`.

## 6. Documentation maintenance automation

### Pre-commit checks

Integrate into the commit skill's pre-commit stage:

1. **Doc sync check**: compare code changes against a doc-mapping table
   - mapping hit but doc not updated → block
   - no mapping but public API changed → warn, do not block
2. **Stale reference check**: when `.claude/` changes, verify markdown links and path references
   - dead link → block
3. **Directory-tree consistency**: when `CLAUDE.md` / `README.md` changes, verify directory trees match reality

### Continuous improvement loop

```
Find issue in use → update rule/skill directly → takes effect next time
                ↓
         periodic AI audit → compare with best practices → optimize by verdict
```

## 7. Optimization checklist

Review regularly and after large changes:

- [ ] CLAUDE.md has no content duplicated in rules/skills
- [ ] CLAUDE.md has no auto-discoverable redundancy (directory structures, file path tables AI can find via Glob/Grep)
- [ ] Always On rule count is 0 (or minimal and each < 30 lines)
- [ ] Every rule has a `paths` or `description` trigger
- [ ] No rule paths conflict with another rule (same file triggers contradictory guidelines)
- [ ] Skill entry file is uppercase `SKILL.md` (not `skill.md`) — some agents do not recognize lowercase
- [ ] SKILL.md >200 lines is evaluated for content movable to `references/` (not a hard cap; keep whole if remaining content is required core flow)
- [ ] SKILL.md frontmatter keeps only `name` and `description`; no redundant fields like `triggers:` or `alwaysApply: false` — trigger words belong in `description`. Exception: harness-required fields (e.g. `hooks:` for PreToolUse/PostToolUse interception) are allowed
- [ ] SKILL.md description length is reasonable (30–500 characters; too short is unclear, too long loses focus)
- [ ] Similar skills have clear boundaries (e.g. code-review reviews, code-simplify refactors)
- [ ] No "role definitions", "not-recommended examples", or generic knowledge
- [ ] Glossary contains only project-specific terms
- [ ] Common commands point to docs, not expand inline
- [ ] Reference paths point to existing files
- [ ] Skills do not explain the framework's own mechanism (e.g. rules auto-load via `paths`) or enumerate specific host rule filenames — the former is framework common knowledge, the latter becomes stale as rules change

### Optional

- [ ] Skill includes `## Help` subcommand printing usage
