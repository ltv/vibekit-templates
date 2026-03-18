# Contributing to VibeKit Templates

Thank you for your interest in contributing! 🎉

## 🌟 How to Contribute

### 1. Adding New Templates

Templates are the heart of VibeKit. Here's how to add one:

#### Step 1: Choose the Right Location

```
templates/
├── {tech_tag}/        # e.g., nextjs, nestjs, reactjs
│   ├── rules/         # Coding standards & patterns
│   ├── agents/        # AI expert personas
│   ├── workflows/     # Development processes
│   ├── skills/        # Code snippets & utilities
│   └── config.md      # Stack configuration
```

#### Step 2: Create Your Template

Create a new `.md` file with YAML frontmatter:

```markdown
---
title: Your Template Title
description: Brief description (1-2 sentences)
tech_tag: nextjs
ide_target: all
category: rule
sort_order: 100
---

# Your Template Title

Your content here...

## Example

\`\`\`typescript
// Code example
\`\`\`

## Best Practices

- Point 1
- Point 2
```

#### Step 3: Frontmatter Guidelines

| Field | Required | Values | Notes |
|-------|----------|--------|-------|
| `title` | ✅ | Any string | Keep it concise |
| `description` | ✅ | Any string | 1-2 sentences max |
| `tech_tag` | ✅ | `nextjs`, `nestjs`, `reactjs`, `global`, etc. | Must match folder name |
| `ide_target` | ✅ | `all`, `cursor`, `windsurf`, `claude`, `copilot` | Use `all` for universal |
| `category` | ✅ | `rule`, `agent`, `workflow`, `skill`, `config` | Determines folder |
| `sort_order` | ⚪ | Number | Lower = higher priority (default: 100) |

### 2. Template Categories Explained

#### **Rules** (`category: rule`)
Coding standards, architectural patterns, best practices.

**Example:**
```markdown
---
title: Async Parallel Fetching
category: rule
---

# Async Parallel Fetching

Use `Promise.all()` for parallel data fetching...
```

#### **Agents** (`category: agent`)
AI expert personas with specific knowledge domains.

**Example:**
```markdown
---
title: Next.js Architect
category: agent
---

You are a senior Next.js architect with 10+ years experience...
```

#### **Workflows** (`category: workflow`)
Step-by-step processes for common development tasks.

**Example:**
```markdown
---
title: Feature Development Workflow
category: workflow
---

1. Create feature branch
2. Write tests first
3. Implement feature
...
```

#### **Skills** (`category: skill`)
Reusable code snippets, utilities, hooks.

**Example:**
```markdown
---
title: useDebounce Hook
category: skill
---

\`\`\`typescript
export function useDebounce<T>(value: T, delay: number): T {
  // implementation
}
\`\`\`
```

#### **Configs** (`category: config`)
Project or IDE configuration files.

**Example:**
```markdown
---
title: TypeScript Config
category: config
file_path: tsconfig.json
---

\`\`\`json
{
  "compilerOptions": { ... }
}
\`\`\`
```

### 3. Quality Guidelines

✅ **Do:**
- Write clear, concise content
- Include code examples
- Add practical use cases
- Test your templates with actual AI assistants
- Use proper Markdown formatting
- Keep templates focused on one topic

❌ **Don't:**
- Include personal opinions without context
- Add overly complex examples
- Duplicate existing templates
- Use proprietary or copyrighted content
- Include sensitive information

### 4. Submission Process

1. **Fork** this repository
2. **Create** a new branch: `git checkout -b add-template-name`
3. **Add** your template file(s)
4. **Test** your template with at least one IDE
5. **Commit** with a descriptive message: `git commit -m "Add: Next.js error handling rule"`
6. **Push** to your fork: `git push origin add-template-name`
7. **Submit** a Pull Request

### 5. Pull Request Template

```markdown
## Description
Brief description of what this template adds.

## Template Details
- **Tech Stack**: Next.js
- **Category**: Rule
- **IDE Target**: All
- **File**: `templates/nextjs/rules/error-handling.md`

## Testing
- [ ] Tested with Cursor
- [ ] Tested with Windsurf
- [ ] Tested with Claude
- [ ] Tested with Copilot

## Checklist
- [ ] YAML frontmatter is complete and valid
- [ ] Content is clear and concise
- [ ] Code examples are included
- [ ] No sensitive information included
- [ ] Follows existing template structure
```

## 🐛 Reporting Issues

Found a bug or have a suggestion?

1. Check [existing issues](https://github.com/yourusername/vibekit-templates/issues)
2. Create a new issue with:
   - Clear title
   - Detailed description
   - Steps to reproduce (if bug)
   - Expected vs actual behavior

## 💡 Suggesting New Stacks

Want to add a new tech stack?

1. Open a discussion in [GitHub Discussions](https://github.com/yourusername/vibekit-templates/discussions)
2. Explain the stack and its use cases
3. Propose initial template structure
4. Wait for community feedback

## 📝 Style Guide

### Markdown

- Use ATX-style headers (`#` not `===`)
- Use fenced code blocks with language tags
- Use `-` for unordered lists
- Use `1.` for ordered lists

### Code Examples

```typescript
// ✅ Good: Clear, commented, realistic
export async function fetchUser(id: string) {
  const response = await fetch(`/api/users/${id}`)
  if (!response.ok) throw new Error('Failed to fetch')
  return response.json()
}

// ❌ Bad: Too abstract, no context
function f(x) { return x }
```

### Naming Conventions

- **Files**: `kebab-case.md` (e.g., `async-parallel-fetching.md`)
- **Titles**: Title Case (e.g., "Async Parallel Fetching")
- **Tech Tags**: lowercase (e.g., `nextjs`, not `NextJS`)

## 🎖️ Recognition

Contributors will be:
- Listed in README.md
- Mentioned in release notes
- Given credit in template metadata (if desired)

## 📞 Questions?

- **GitHub Discussions**: For general questions
- **GitHub Issues**: For bugs and feature requests
- **Email**: support@vibekit.dev

---

**Thank you for making VibeKit Templates better!** 🙏
