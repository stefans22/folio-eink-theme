# Folio E-Ink Theme for Home Assistant

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://github.com/hacs/integration)

A clean grayscale theme for Home Assistant dashboards on e-ink and other grayscale displays.

- **Grayscale only:** black ink on a plain white page. Every state, badge and domain color is mapped to gray.
- **No lines:** no borders, shadows or dividers. Cards blend into the page, so the dashboard reads as one clean sheet, separated only by whitespace.
- **Readable graphs:** each series gets a clearly different gray.

Tuned for 8-bit (256 level) grayscale panels. On panels with only a few shades (4 or 16), mid-grays may look speckled.

## Installation

### HACS (recommended)

1. Open **HACS** in Home Assistant.
2. Open the menu (top right), choose **Custom repositories**, and add this repository's URL with type **Theme**.
3. Search for **Folio E-Ink Theme** and download it.
4. Follow [Enable themes](#enable-themes) below.

### Manual

Copy `themes/folio.yaml` to `/config/themes/folio.yaml`, then follow [Enable themes](#enable-themes).

### Enable themes

If you haven't used themes before, add this to `configuration.yaml`:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

If `configuration.yaml` already has a `frontend:` key, add only the `themes:` line under it.

Restart Home Assistant. After that, the `frontend.reload_themes` action is enough to pick up changes to the theme file.

## Usage

- **Per dashboard view (recommended for an e-ink device):** edit the dashboard, edit the view, and set **Theme** to `Folio E-Ink`.
- **Per user:** open your profile and set **Theme** to `Folio E-Ink`. A separate user for the e-ink device keeps your other devices on their usual theme.

## Customizing

All values are in `themes/folio.yaml`. Common tweaks:

| Variable | Default | Effect |
|---|---|---|
| `primary-background-color` | `#ffffff` | Page background. Set a light gray (e.g. `#ececec`) to make individual cards visible. |
| `ha-card-border-radius` | `12px` | Set to `0` for square cards. |
| `secondary-text-color` | `#555555` | Labels and secondary info. |

Files installed by HACS are overwritten on update, so keep a copy of your changes.

## Tips for e-ink dashboards

- Use tile and entity cards with few rows. They read best at a glance.
- Avoid animated cards and camera feeds. E-ink refreshes slowly.

## Releases

Versions are released automatically by [semantic-release](https://semantic-release.gitbook.io/) from [Conventional Commits](https://www.conventionalcommits.org/) on `main`: `fix:` → patch, `feat:` → minor, `feat!:` / `BREAKING CHANGE:` → major. Each release becomes a GitHub release, which HACS shows as the theme's version and offers as an update.

## License

[MIT](LICENSE)
