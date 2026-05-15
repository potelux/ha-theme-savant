# Savant — Home Assistant Theme

A Home Assistant theme that mirrors the aesthetic of the **Savant** luxury home-automation system: deep near-black surfaces, warm champagne-gold accents, ultra-light typography, and generous negative space.

---

## Preview

> *Dark, minimal, premium. Every control feels intentional.*

The theme ships two variants selectable from your profile:
- **Savant** — the primary variant
- **Savant Dark** — explicit alias, identical palette

---

## Installation via HACS (recommended)

1. Make sure [HACS](https://hacs.xyz) is installed.
2. In HACS, go to **Frontend** → click the three-dot menu → **Custom repositories**.
3. Paste your repository URL and select **Theme** as the category. Click **Add**.
4. Search for **Savant** and click **Download**.
5. Restart Home Assistant (or reload themes under Developer Tools → YAML → `frontend.reload_themes`).
6. Go to your **Profile → Theme → Savant**.

---

## Manual installation

1. Copy `themes/savant.yaml` into your `config/themes/` folder.
2. Add to `configuration.yaml`:
   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```
3. Restart Home Assistant.
4. Profile → Theme → **Savant**.

---

## Optional: DM Sans font

Savant uses an ultra-thin geometric sans-serif. To match it exactly, add the following as a Lovelace resource:

**Settings → Dashboards → Resources → Add resource**

| Field | Value |
|-------|-------|
| URL | `https://fonts.googleapis.com/css2?family=DM+Sans:wght@200;300;400;500&display=swap` |
| Resource type | CSS stylesheet |

---

## Palette

| Role | Hex |
|------|-----|
| Background | `#0C0C0F` |
| Surface | `#18181C` |
| Accent (gold) | `#C9A96E` |
| Primary text | `#F0EDE8` |
| Secondary text | `#8A8A94` |
| Active / success | `#7EC8A0` |
| Cool / info | `#6EB6C9` |
| Error | `#C96E6E` |

---

## Variables covered

- Sidebar, header, navigation
- Cards (background, border, radius, shadow)
- Sliders and toggles
- Input fields and dropdowns
- Chips and badges
- All domain state colors (lights, climate, locks, alarms, binary sensors)
- Energy dashboard colors
- Mini Media Player (HACS card)
- Typography

---

## License

MIT
