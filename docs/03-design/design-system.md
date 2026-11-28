# Design System

> **Phase:** 03 – Design  
> **Owner Agent:** `ui-ux-designer`  
> **Skill:** `.agents/skills/ui-ux-design/SKILL.md`  
> **Approval Status:** `Draft` | `In Review` | `Approved`

---

## 1. Design Tokens

### Color Palette (Semantic)
| Token | Light Mode | Dark Mode | Usage |
| :--- | :--- | :--- | :--- |
| `--bg-canvas` | `<#ffffff>` | `<#0f172a>` | Page background |
| `--bg-surface` | `<#f8fafc>` | `<#1e293b>` | Cards, modals |
| `--text-primary` | `<#0f172a>` | `<#f8fafc>` | Body & headings |
| `--accent-primary` | `<#2563eb>` | `<#3b82f6>` | Primary CTAs |
| `--status-error` | `<#dc2626>` | `<#ef4444>` | Validation / destructive |

### Typography & Spacing
- **Font Families:** `<Primary sans, monospace>`
- **Type Scale:** `<xs / sm / base / lg / xl / 2xl sizes and line heights>`
- **Spacing Scale:** `4px` base unit (`4, 8, 12, 16, 24, 32, 48, 64`)
- **Border Radii & Elevation:** `<sm / md / lg radii and shadow tokens>`

## 2. Component Specifications

### `Button`
- **Variants:** `primary`, `secondary`, `ghost`, `destructive`
- **Sizes:** `sm`, `md`, `lg`
- **States:** `default`, `hover`, `focus-visible`, `disabled`, `loading`
- **Accessibility:** Native `<button>`, `aria-busy` while loading, disabled when submitting.

### `Input / FormField`
- **Props:** `label`, `name`, `type`, `placeholder`, `helperText`, `error`, `required`
- **States:** `default`, `focus`, `error`, `disabled`, `readOnly`
- **Accessibility:** Explicit `<label for>`, `aria-invalid`, `aria-describedby` linked to error text.

### `<Additional Components>`
- `<Document Modal, Table, Toast, Badge, Card, EmptyState, etc. as required by UI-UX.md>`
