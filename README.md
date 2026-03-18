# VibeKit Templates 🚀

Open-source collection of AI coding assistant templates for Cursor, Windsurf, Claude, and GitHub Copilot.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

## 📖 Overview

VibeKit Templates is a curated collection of **rules, agents, workflows, and skills** designed to enhance your AI coding experience across multiple IDEs and AI assistants.

### What's Inside?

- **🌐 Global Rules**: Universal coding standards and best practices
- **📚 Tech-Specific Templates**: Optimized for Next.js, NestJS, React, Cloudflare, and more
- **🤖 AI Agents**: Expert personas for architecture, DevOps, QA
- **🔄 Workflows**: Step-by-step SOPs for common development tasks
- **🛠️ Skills**: Reusable code snippets and utilities
- **⚙️ Configs**: IDE-specific configuration templates

## 🎯 Supported Stacks

| Stack | Rules | Agents | Workflows | Skills |
|-------|-------|--------|-----------|--------|
| **Next.js** | ✅ | ✅ | ✅ | ✅ |
| **NestJS** | ✅ | ✅ | ✅ | ✅ |
| **React** | ✅ | ✅ | ✅ | ✅ |
| **Cloudflare** | ✅ | - | - | - |
| **MolecularJS** | ✅ | - | - | - |
| **Global** | ✅ | ✅ | ✅ | - |

## 📁 Structure

```
templates/
├── global/           # Universal rules for all projects
├── nextjs/          # Next.js specific templates
│   ├── rules/       # Coding rules and patterns
│   ├── agents/      # AI expert personas
│   ├── workflows/   # Development workflows
│   └── skills/      # Reusable code snippets
├── nestjs/          # NestJS templates
├── reactjs/         # React templates
├── cloudflare/      # Cloudflare Workers/Pages
├── database/        # Database-specific rules
├── deploy/          # Deployment configurations
└── personas/        # Role-based AI personas
```

## 🚀 Quick Start

### 1. Browse Templates

Explore the `templates/` directory to find templates for your stack.

### 2. Use with VibeKit (Recommended)

Visit [vibekit.dev](https://vibekit.dev) to generate a custom kit:
1. Select your IDE (Cursor, Windsurf, Claude, Copilot)
2. Choose your tech stack
3. Download a ZIP with all relevant templates

### 3. Manual Installation

Copy templates directly to your project:

**For Cursor:**
```bash
cp templates/nextjs/rules/*.md .cursor/rules/
```

**For Windsurf:**
```bash
cp templates/nextjs/rules/*.md .windsurf/rules/
cp templates/nextjs/workflows/*.md .windsurf/workflows/
```

**For Claude:**
```bash
cp templates/nextjs/rules/*.md .claude/rules/
```

## 📝 Template Format

Each template is a Markdown file with YAML frontmatter:

```markdown
---
title: Async Parallel Fetching
description: Best practices for parallel data fetching in Next.js
tech_tag: nextjs
ide_target: all
category: rule
sort_order: 10
---

# Async Parallel Fetching

Your template content here...
```

### Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `title` | ✅ | Display name |
| `description` | ✅ | Short description |
| `tech_tag` | ✅ | Stack identifier (nextjs, nestjs, global, etc.) |
| `ide_target` | ✅ | Target IDE (all, cursor, windsurf, claude, copilot) |
| `category` | ✅ | Type (rule, agent, workflow, skill, config) |
| `sort_order` | ⚪ | Display order (default: 100) |

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Adding a New Template

1. Fork this repository
2. Create a new `.md` file in the appropriate folder
3. Add YAML frontmatter with required fields
4. Write your template content
5. Submit a pull request

### Template Categories

- **rule**: Coding standards, patterns, best practices
- **agent**: AI expert personas (e.g., "Senior Architect")
- **workflow**: Step-by-step development processes
- **skill**: Reusable code snippets and utilities
- **config**: IDE or project configuration files

## 📊 Stats

- **41 Templates** across 12 tech stacks
- **4 IDE Targets** supported
- **5 Categories** (rules, agents, workflows, skills, configs)

## 🔗 Related Projects

- **[VibeKit](https://vibekit.dev)** - Web app to generate custom template kits
- **[vide-code](https://github.com/yourusername/vide-code)** - The main VibeKit platform

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

## 💬 Community

- **Issues**: [GitHub Issues](https://github.com/yourusername/vibekit-templates/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/vibekit-templates/discussions)

---

**Made with ❤️ by the VibeKit community**
