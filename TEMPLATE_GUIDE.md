# Template System - Complete Guide

Hướng dẫn đầy đủ về hệ thống templates: cấu trúc, sync, load, và cách sử dụng.

---

## 📋 Mục lục

1. [Tổng quan](#1-tổng-quan)
2. [Cấu trúc hiện tại](#2-cấu-trúc-hiện-tại)
3. [Tech Tag Definition](#3-tech-tag-definition)
4. [Quy trình Sync (File → Database)](#4-quy-trình-sync-file--database)
5. [Quy trình Load (Database → UI)](#5-quy-trình-load-database--ui)
6. [Cách thêm Template mới](#6-cách-thêm-template-mới)
7. [Troubleshooting](#7-troubleshooting)
8. [Best Practices](#8-best-practices)

---

## 1. Tổng quan

### Luồng dữ liệu

```
┌─────────────────┐
│  .md Files      │  1. Developer tạo/edit
│  (File System)  │
└────────┬────────┘
         │
         │ 2. bun run sync:apply
         ↓
┌─────────────────┐
│  sync-templates │  3. Parse YAML + content
│  (Script)       │     tech_tag = folder đầu tiên
└────────┬────────┘
         │
         │ 4. INSERT OR REPLACE
         ↓
┌─────────────────┐
│  master_templates│  5. Store in D1
│  (Database)     │
└────────┬────────┘
         │
         │ 6. API call: POST /api/kit/generate
         ↓
┌─────────────────┐
│  Backend API    │  7. Query: WHERE tech_tag IN ('global', ...tags)
│  (Worker)       │
└────────┬────────┘
         │
         │ 8. Return JSON
         ↓
┌─────────────────┐
│  Frontend UI    │  9. Display + Download ZIP
│  (Next.js)      │
└─────────────────┘
```

---

## 2. Cấu trúc hiện tại

### 2.1 Folder Structure

```
templates/
├── backend/              # tech_tag: "backend"
│   └── hono-cloudflare.md
├── base/                 # tech_tag: "base" (chỉ load khi chọn)
│   ├── code-quality.md
│   ├── git-workflow.md
│   └── typescript.md
├── cloudflare/           # tech_tag: "cloudflare"
│   └── config.md
├── database/             # tech_tag: "database"
│   └── cloudflare-d1.md
├── deploy/               # tech_tag: "deploy"
│   └── cloudflare-pages.md
├── frontend/             # tech_tag: "frontend"
│   ├── nextjs-app-router.md
│   └── nextjs-cloudflare.md
├── global/               # tech_tag: "global" (LUÔN load)
│   └── rules.md
├── moleculerjs/          # tech_tag: "moleculerjs"
│   └── config.md
├── nestjs/               # tech_tag: "nestjs"
│   ├── SKILL.md
│   ├── metadata.json
│   └── rules/
│       ├── _sections.md
│       └── _template.md
├── nextjs/               # tech_tag: "nextjs"
│   ├── SKILL.md
│   ├── README.md
│   ├── metadata.json
│   └── rules/
│       ├── _sections.md
│       ├── _template.md
│       ├── async-parallel.md
│       ├── bundle-dynamic-imports.md
│       └── ... (10 rules)
├── personas/             # tech_tag: "personas"
│   ├── architect.md
│   ├── devops.md
│   └── qa-engineer.md
└── reactjs/              # tech_tag: "reactjs"
    └── (empty)
```

**Tổng cộng:** 33 files

### 2.2 Database State

**By tech_tag:**

| tech_tag | Count | Files |
|----------|-------|-------|
| `nextjs` | 13 | SKILL.md, README.md, 10 rules, _sections, _template |
| `nestjs` | 4 | SKILL.md, _sections, _template, metadata |
| `base` | 3 | code-quality, git-workflow, typescript |
| `personas` | 3 | architect, devops, qa-engineer |
| `frontend` | 2 | nextjs-app-router, nextjs-cloudflare |
| `backend` | 1 | hono-cloudflare |
| `cloudflare` | 1 | config |
| `database` | 1 | cloudflare-d1 |
| `deploy` | 1 | cloudflare-pages |
| `global` | 1 | rules |
| `moleculerjs` | 1 | config |

**By category:**

| category | Count |
|----------|-------|
| `rule` | 26 |
| `skill` | 2 |
| `config` | 3 |
| `agent` | 0 |
| `workflow` | 0 |

---

## 3. Tech Tag Definition

### 3.1 Cách xác định tech_tag

**`tech_tag` = Tên folder đầu tiên trong path**

```typescript
// sync-templates.ts - Line 90
const parts = relPath.split('/')
const techTag = parts[0]  // ← Folder đầu tiên
```

### 3.2 Ví dụ cụ thể

**File: `deploy/cloudflare-pages.md`**
```typescript
relPath = "deploy/cloudflare-pages.md"
parts = ["deploy", "cloudflare-pages.md"]
techTag = parts[0]  // "deploy"

→ Database: { tech_tag: "deploy" }
```

**File: `nextjs/rules/async-parallel.md`**
```typescript
relPath = "nextjs/rules/async-parallel.md"
parts = ["nextjs", "rules", "async-parallel.md"]
techTag = parts[0]  // "nextjs"

→ Database: { tech_tag: "nextjs" }
```

**File: `base/code-quality.md`**
```typescript
relPath = "base/code-quality.md"
parts = ["base", "code-quality.md"]
techTag = parts[0]  // "base"

→ Database: { tech_tag: "base" }
```

### 3.3 Override với YAML

**Logic ưu tiên:**
```typescript
tech_tag: raw.tech_tag || techTag  // YAML > Folder name
```

**Ví dụ override:**
```markdown
---
tech_tag: cloudflare  # ← Override
category: workflow
title: Cloudflare Pages Deployment
---

# Cloudflare Pages Deployment
```

→ Database: `{ tech_tag: "cloudflare" }` (không phải "deploy")

### 3.4 Mapping hiện tại

| File Path | tech_tag | Nguồn |
|-----------|----------|-------|
| `nextjs/rules/async-parallel.md` | `nextjs` | Folder |
| `deploy/cloudflare-pages.md` | `deploy` | Folder |
| `database/cloudflare-d1.md` | `database` | Folder |
| `base/code-quality.md` | `base` | Folder |
| `global/rules.md` | `global` | Folder |

**⚠️ Vấn đề:** 3 files về Cloudflare có 3 tech_tag khác nhau:
- `cloudflare/config.md` → `cloudflare`
- `deploy/cloudflare-pages.md` → `deploy`
- `database/cloudflare-d1.md` → `database`

---

## 4. Quy trình Sync (File → Database)

### 4.1 File Structure

**Cấu trúc file .md:**

```markdown
---
tech_tag: nextjs
ide_target: all
category: rule
file_path: rules/async-parallel.md
title: Parallel Data Fetching
description: Use Promise.all() for independent operations
sort_order: 10
---

# Parallel Data Fetching

**Impact: CRITICAL**

Content here...
```

**YAML Frontmatter (optional):**
- `tech_tag` - Override folder name
- `ide_target` - Default: `all` (cursor, windsurf, claude, copilot)
- `category` - Override auto-detect
- `file_path` - Path khi download
- `title` - Override auto-generate
- `description` - Mô tả ngắn
- `sort_order` - Thứ tự hiển thị (default: 100)

### 4.2 Auto-derive Metadata

**Mapping rules:**

| Folder/File | Category |
|-------------|----------|
| `rules/` | `rule` |
| `agents/` | `agent` |
| `workflows/` | `workflow` |
| `skills/` | `skill` |
| `configs/` | `config` |
| `agent.md` | `agent` |
| `workflow.md` | `workflow` |
| `skill.md` | `skill` |

**Example:**
```typescript
// File: nextjs/rules/async-parallel.md
{
  tech_tag: "nextjs",        // từ folder đầu tiên
  category: "rule",          // từ folder "rules/"
  file_path: "rules/async-parallel.md",
  title: "Async Parallel",   // từ filename
  id: "nextjs-rule-async-parallel"
}
```

### 4.3 Sync Commands

```bash
# Dry run - xem preview
bun run sync

# Sync to remote D1
bun run sync:apply

# Sync to local D1
bun run sync:local
```

**Output example:**
```
📂 Reading templates from: /path/to/templates

✅ [nextjs] nextjs-rule-async-parallel — rule — "Async Parallel"
🔧 [deploy] deploy-rule-cloudflare-pages — rule — "Cloudflare Pages"

📊 Total: 33 templates (33 unique IDs)
✅ Synced 33 templates to D1 (remote)
```

**Ký hiệu:**
- ✅ = Có YAML frontmatter đầy đủ
- 🔧 = Auto-derived metadata

### 4.4 Database Schema

```sql
CREATE TABLE master_templates (
  id TEXT PRIMARY KEY,              -- nextjs-rule-async-parallel
  tech_tag TEXT NOT NULL,           -- nextjs
  ide_target TEXT NOT NULL,         -- all, cursor, windsurf, claude
  category TEXT NOT NULL,           -- rule, agent, workflow, skill
  file_path TEXT NOT NULL,          -- rules/async-parallel.md
  title TEXT NOT NULL,              -- Parallel Data Fetching
  description TEXT NOT NULL,        -- Use Promise.all()...
  content TEXT NOT NULL,            -- Full markdown content
  sort_order INTEGER DEFAULT 100,   -- Display order
  updated_at INTEGER DEFAULT (unixepoch())
);
```

### 4.5 Example: deploy/cloudflare-pages.md

**File content:**
```markdown
# Cloudflare Pages Deployment

## Deploy via Wrangler
```bash
wrangler pages deploy ./out --project-name my-app
```
```

**Sync output:**
```
🔧 [deploy] deploy-rule-cloudflare-pages — rule — "Cloudflare Pages"
```

**Database record:**
```sql
{
  id: 'deploy-rule-cloudflare-pages',
  tech_tag: 'deploy',              -- từ folder name
  ide_target: 'all',
  category: 'rule',                -- auto-detect (fallback)
  file_path: 'rules/cloudflare-pages.md',
  title: 'Cloudflare Pages',
  description: '',
  content: '# Cloudflare Pages Deployment...',
  sort_order: 100
}
```

---

## 5. Quy trình Load (Database → UI)

### 5.1 User Request

**Frontend (Next.js):**
```typescript
const response = await fetch('/api/kit/generate', {
  method: 'POST',
  body: JSON.stringify({
    tech_tags: ['nextjs', 'cloudflare'],
    ide_target: 'cursor'
  })
})
```

### 5.2 Backend Query

**Worker (Hono):**
```typescript
// worker/src/datasources/templates.ts
const tags = ['global', ...techTags]  // ['global', 'nextjs', 'cloudflare']

const templates = await db.prepare(`
  SELECT * FROM master_templates
  WHERE tech_tag IN (?, ?, ?)
    AND (ide_target = ? OR ide_target = 'all')
  ORDER BY sort_order ASC
`).bind('global', 'nextjs', 'cloudflare', 'cursor').all()
```

**⚠️ Quan trọng:** `'global'` luôn được thêm tự động!

### 5.3 Load Scenarios

**Scenario 1: User chọn Next.js**
```json
{ "tech_tags": ["nextjs"], "ide_target": "cursor" }
```

**Query:**
```sql
WHERE tech_tag IN ('global', 'nextjs')
```

**Result:** 14 templates
- 1 từ `global/`
- 13 từ `nextjs/`

**KHÔNG load:**
- `base/*` (code-quality, typescript, git-workflow)
- `deploy/*`, `database/*`, `backend/*`

---

**Scenario 2: User chọn Next.js + Cloudflare**
```json
{ "tech_tags": ["nextjs", "cloudflare"], "ide_target": "cursor" }
```

**Query:**
```sql
WHERE tech_tag IN ('global', 'nextjs', 'cloudflare')
```

**Result:** 15 templates
- 1 từ `global/`
- 13 từ `nextjs/`
- 1 từ `cloudflare/` (config.md)

**KHÔNG load:**
- `deploy/cloudflare-pages.md` (tech_tag = 'deploy')
- `database/cloudflare-d1.md` (tech_tag = 'database')

---

**Scenario 3: User chọn Next.js + Cloudflare + Deploy**
```json
{ "tech_tags": ["nextjs", "cloudflare", "deploy"], "ide_target": "cursor" }
```

**Query:**
```sql
WHERE tech_tag IN ('global', 'nextjs', 'cloudflare', 'deploy')
```

**Result:** 16 templates
- 1 từ `global/`
- 13 từ `nextjs/`
- 1 từ `cloudflare/`
- 1 từ `deploy/` (cloudflare-pages.md) ✅

---

**Scenario 4: Muốn load base rules**

**Vấn đề:** `base/*` chỉ load khi user chọn `tech_tags: ['base']`

**Giải pháp 1:** Di chuyển `base/` → `global/`
```bash
mv base/*.md global/
```

**Giải pháp 2:** Sửa code
```typescript
const tags = ['global', 'base', ...techTags]
```

**Giải pháp 3:** Thêm vào preset
```json
{ "tech_tags": ["base", "nextjs", "cloudflare"] }
```

### 5.4 Response Format

**Grouped for UI:**
```javascript
{
  grouped: [
    {
      category: 'rule',
      label: 'Global Rules',
      icon: '📜',
      files: [
        { file_path: 'rules/git-workflow.md', title: 'Git Workflow' },
        { file_path: 'rules/async-parallel.md', title: 'Parallel Data Fetching' }
      ]
    },
    {
      category: 'skill',
      label: 'Skills (Tools)',
      icon: '🛠️',
      files: [...]
    }
  ],
  files: [...],  // Flat list với content cho ZIP
  total: 16
}
```

### 5.5 Download ZIP Structure

```
vibekit-nextjs-cloudflare.zip
└── .cursor/                    # hoặc .windsurf/, .claude/
    ├── rules/
    │   ├── git-workflow.md
    │   └── async-parallel.md
    └── skills/
        └── workers-optimization.md
```

---

## 6. Cách thêm Template mới

### 6.1 Thêm rule mới cho Next.js

**Bước 1: Tạo file**
```bash
cd worker/skill-library/templates/nextjs/rules
touch server-actions-validation.md
```

**Bước 2: Viết nội dung**
```markdown
---
title: Server Actions Validation
description: Always validate Server Actions input with Zod
---

## Server Actions Validation

**Impact: HIGH**

**Incorrect:**
```typescript
"use server"
export async function createPost(formData: FormData) {
  const title = formData.get('title')  // ❌ No validation
  await db.post.create({ title })
}
```

**Correct:**
```typescript
"use server"
import { z } from 'zod'

const schema = z.object({
  title: z.string().min(1).max(100)
})

export async function createPost(formData: FormData) {
  const data = schema.parse({
    title: formData.get('title')
  })
  await db.post.create(data)
}
```

**Reference:** [Next.js Server Actions](https://nextjs.org/docs)
```

**Bước 3: Sync**
```bash
cd worker
bun run sync:apply
```

**Output:**
```
✅ [nextjs] nextjs-rule-server-actions-validation — rule — "Server Actions Validation"
📊 Total: 34 templates
```

### 6.2 Thêm tech stack mới (Python)

**Bước 1: Tạo folder**
```bash
mkdir -p templates/python/rules
```

**Bước 2: Tạo SKILL.md**
```markdown
---
name: python-best-practices
tech_tag: python
category: skill
---

# Python Best Practices

## When to Apply
- Writing Python applications
- Code review

## References
- [PEP 8](https://peps.python.org/pep-0008/)
```

**Bước 3: Tạo rules**
```bash
touch templates/python/rules/type-hints.md
touch templates/python/rules/pep8-style.md
```

**Bước 4: Sync**
```bash
bun run sync:apply
```

### 6.3 Override tech_tag

**Use case:** File trong `deploy/` nhưng muốn `tech_tag: cloudflare`

```markdown
---
tech_tag: cloudflare  # ← Override folder name "deploy"
category: workflow
title: Cloudflare Pages Deployment
---

# Cloudflare Pages Deployment
```

**Result:**
```javascript
{
  tech_tag: "cloudflare",  // Không phải "deploy"
  category: "workflow"
}
```

---

## 7. Troubleshooting

### 7.1 Template không xuất hiện

**Nguyên nhân:**
- `tech_tag` không match với user selection
- `ide_target` không match

**Check database:**
```bash
npx wrangler d1 execute vibekit-db --remote --command="SELECT id, tech_tag, ide_target FROM master_templates WHERE id LIKE '%your-template%'"
```

**Giải pháp:**
- Kiểm tra `tech_tag` = folder name đầu tiên
- Hoặc thêm YAML override
- Hoặc user phải chọn đúng tech_tag

### 7.2 Duplicate IDs

**Script tự động handle:**
```typescript
if (seenIds.has(meta.id)) {
  meta.id = `${tech_tag}-${full-path-with-dashes}`
}
```

**Hoặc set manual:**
```yaml
---
id: nextjs-advanced-async-parallel
---
```

### 7.3 File không được sync

**Check:**
```bash
bun run sync  # Dry run

# Nếu thấy [SKIP], check:
# 1. File có extension .md?
# 2. Content có ít nhất 10 characters?
# 3. File có trong templates/ folder?
```

### 7.4 base/ không tự động load

**Vấn đề:** `base/*` chỉ load khi chọn `tech_tags: ['base']`

**Giải pháp tốt nhất:** Di chuyển vào `global/`
```bash
mv templates/base/*.md templates/global/
```

---

## 8. Best Practices

### 8.1 Naming Convention

```
✅ GOOD:
- async-parallel-fetching.md
- server-actions-validation.md
- di-constructor-injection.md

❌ BAD:
- AsyncParallelFetching.md
- server_actions_validation.md
```

### 8.2 YAML Frontmatter

**Minimal (auto-derive):**
```yaml
---
title: My Rule
description: Short description
---
```

**Full control:**
```yaml
---
id: custom-unique-id
tech_tag: nextjs
ide_target: cursor
category: rule
file_path: rules/custom-path.md
title: My Rule
description: Short description
sort_order: 10
---
```

### 8.3 Content Structure

```markdown
## Rule Title

**Impact: CRITICAL/HIGH/MEDIUM/LOW**

Brief explanation.

**Incorrect:**
```code```

**Correct:**
```code```

**Why this matters:**
- Reason 1
- Reason 2

**Reference:** [Link](url)
```

### 8.4 File Organization

**Recommended:**
```
tech-stack/
├── SKILL.md           # Main skill definition
├── README.md          # Human docs (skip sync)
├── metadata.json      # Stats (skip sync)
└── rules/             # Flat list
    ├── _template.md   # Template (skip sync)
    ├── _sections.md   # Sections (skip sync)
    ├── prefix-rule-1.md
    └── prefix-rule-2.md
```

**Skip files từ sync:**
- `README.md` - Human documentation
- `metadata.json` - Metadata
- `_*.md` - Internal docs/templates

### 8.5 Folder Structure Best Practice

**❌ Hiện tại (phân tán):**
```
templates/
├── cloudflare/config.md          # tech_tag: cloudflare
├── deploy/cloudflare-pages.md    # tech_tag: deploy
└── database/cloudflare-d1.md     # tech_tag: database
```

**✅ Đề xuất (gom lại):**
```
templates/
└── cloudflare/
    ├── SKILL.md
    └── rules/
        ├── workers-optimization.md
        ├── pages-deployment.md
        └── d1-query-patterns.md
```

---

## 9. Quick Reference

### Commands

```bash
# Preview sync
bun run sync

# Sync to remote D1
bun run sync:apply

# Sync to local D1
bun run sync:local

# Check database
npx wrangler d1 execute vibekit-db --remote --command="SELECT COUNT(*) FROM master_templates"
```

### File Locations

- Templates: `worker/skill-library/templates/`
- Sync script: `worker/scripts/sync-templates.ts`
- API routes: `worker/src/routes/kit.ts`
- Database queries: `worker/src/datasources/templates.ts`

### Key Concepts

- **tech_tag** = Folder name đầu tiên (hoặc YAML override)
- **ide_target** = IDE compatibility (all, cursor, windsurf, claude)
- **category** = File type (rule, agent, workflow, skill, config)
- **file_path** = Download path (rules/async-parallel.md)
- **global** = Always loaded (auto-added to query)
- **base** = Only loaded when selected (NOT auto-added)

### Logic Flow

```
File path → tech_tag (folder[0]) → Database → Query (WHERE tech_tag IN (...)) → UI → ZIP
```

---

## 10. Tóm tắt

**Cấu trúc hiện tại:**
- 33 files trong 11 folders
- Mỗi folder = 1 tech_tag
- `global/` luôn load, `base/` chỉ load khi chọn

**Tech tag:**
- `tech_tag = parts[0]` (folder đầu tiên)
- Có thể override bằng YAML frontmatter

**Sync process:**
- Parse YAML + content
- Auto-derive metadata từ path
- INSERT OR REPLACE vào D1

**Load process:**
- User chọn tech_tags
- Query: `WHERE tech_tag IN ('global', ...tags)`
- Return grouped + flat files
- Download ZIP theo IDE

**Vấn đề chính:**
- Files metadata (README, _template) cũng bị sync
- `base/` không tự động load
- Folder structure phân tán (cloudflare files ở 3 nơi)

**Giải pháp:**
- Skip metadata files
- Di chuyển `base/` → `global/`
- Reorganize theo tech stack
