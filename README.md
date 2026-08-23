# Ideas Hub

Central incubator for project ideas. Capture → Mature → Roadmap → Execute.

**Repository:** https://github.com/danielvg92/ideas-hub

## Structure

```
ideas-hub/
├── inbox/          ← Raw ideas, just captured
├── cocinando/      ← Ideas being matured
├── roadmap/        ← Quarterly roadmaps
├── archive/        ← Discarded or completed ideas
└── _templates/     ← Idea templates
```

## How It Works

1. **Capture**: Tell me an idea → I save it to `inbox/`
2. **Mature**: We brainstorm → move to `cocinando/`
3. **Roadmap**: Prioritize → generate quarterly plan
4. **Execute**: Extract to its own repo/project

## Ideas Index

| Idea | Status | Tags | Captured |
|------|--------|------|----------|
| [Home Assistant Smart Home](inbox/home-assistant-smart-home/idea.md) | inbox | home-automation, iot, home-assistant, smart-home | 2026-08-23 |

## Notion Sync

✅ **Configured and ready.**

- **Database**: [Ideas Hub](https://app.notion.com/780af6fa548041a0bfdef408ad4b5259)
- **Direction**: Bidirectional (Notion ↔ Hub)
- **Config**: `.notion-sync.json` (gitignored for security)

### Properties
| Notion Property | Type | Values |
|-----------------|------|--------|
| Title | title | Idea name |
| Status | select | inbox, cocinando, activo, archive |
| Tags | multi-select | Custom tags |
| Description | rich_text | Original idea |
| Slug | rich_text | kebab-case identifier |
| Capturada | date | Capture date |
| Prioridad | select | baja, media, alta, critica |

### Usage
- **Mobile capture**: Add idea in Notion → sync to repo
- **Repo changes**: Push to GitHub → reflect in Notion
- **Sync command**: `ideas-hub sync` (when implemented)
