# UI/UX Specification

> **Phase:** 03 – Design  
> **Owner Agent:** `ui-ux-designer`  
> **Skill:** `.agents/skills/ui-ux-design/SKILL.md`  
> **Approval Status:** `Draft` | `In Review` | `Approved`

---

## 1. Information Architecture & Navigation

`<Describe primary navigation structure (sidebar, top bar, breadcrumbs, mobile drawer) and role-based visibility.>`

## 2. Screen Inventory

| Screen ID | Route / Path | Screen Name | User Roles | Linked Stories / Flows |
| :--- | :--- | :--- | :--- | :--- |
| `SCR-01` | `/` | `<Home / Dashboard>` | `<All>` | `US-001` |

## 3. Screen Wireframes & Specifications

### `SCR-01`: `<Screen Name>`
- **Purpose:** `<What the user accomplishes on this screen>`
- **Layout Wireframe:**
  ```text
  +--------------------------------------------------+
  | Header / Primary Navigation                      |
  +------------+-------------------------------------+
  | Sidebar    | Main Content Area                   |
  |            | - Primary Action                    |
  |            | - Data View / Form                  |
  +------------+-------------------------------------+
  ```
- **Interactive States:**
  - **Loading:** `<Skeleton / spinner behavior>`
  - **Empty:** `<Empty state copy and CTA>`
  - **Error:** `<Inline/banner error and retry action>`
  - **Unauthorized:** `<Redirect or 403 view>`

## 4. Responsive Breakpoints

| Breakpoint | Width Range | Layout Adjustments |
| :--- | :--- | :--- |
| Mobile | `< 640px` | `<Single column, collapsed drawer>` |
| Tablet | `640px – 1024px` | `<2-column grid, compact nav>` |
| Desktop | `> 1024px` | `<Full multi-column workspace>` |

## 5. Accessibility Requirements (WCAG 2.1 AA)

- Keyboard-only navigation across all interactive controls with visible focus rings.
- Semantic HTML landmarks (`header`, `nav`, `main`, `footer`) and descriptive `aria-label`s.
- Minimum contrast ratio `4.5:1` for normal text and `3:1` for large text/UI controls.

## 6. Sign-Off

- [ ] Approved by Product Owner / Human Lead
