<p align="center">
  <img src="docs/dvilos-logo.png" alt="dvilOS logo" width="112" height="112" />
</p>

<h1 align="center">dvilOS Store Catalog</h1>

Curated application catalog for **dvilOS Store**, the native software center in [dvilOS](https://github.com/dieg0v/dvilOS).

`dvilOS Store` fetches `catalog.json` directly from the `main` branch of this repository (with a local cache for offline use). Any changes pushed here appear in **dvilOS Store** as soon as you click **Refresh** — no new `dvilOS` release required.

## `catalog.json` Format

The catalog uses version 2, which supports multiple languages.

```json
{
  "version": 2,
  "categories": {
    "multimedia": {
      "en": "Multimedia",
      "es": "Multimedia"
    },
    "system": {
      "en": "System & Virtualization",
      "es": "Sistema y virtualización"
    }
  },
  "apps": [
    {
      "id": "gimp",
      "name": "GIMP",
      "category": "multimedia",
      "description": {
        "en": "Advanced image editor.",
        "es": "Editor avanzado de imágenes."
      },
      "icon": "gimp",
      "type": "nixpkgs",
      "attr": "gimp",
      "tryAttr": "gimp"
    }
  ]
}
```

### Languages and Fallback

- `version`: `2` for the multi-language format.
- `categories`: maps stable lowercase category IDs to localized display labels. Define each category once and reference its ID from applications, so filtering and grouping remain consistent across languages.
- Localized fields are objects mapping language codes (such as `"en"` and `"es"`) or regional locales (such as `"es_ES"`) to text. Always include an `"en"` entry as the default. Add other language keys to support more languages.

**dvilOS Store** detects the system language from `LC_ALL`, `LC_MESSAGES`, and `LANG`, in that order, and uses the Qt system locale if none is set. For example, `es_ES.UTF-8` is normalized to `es_ES`. It then selects text in this order:

1. The exact locale (e.g. `"es_ES"`).
2. The base language (e.g. `"es"`).
3. English (`"en"`).
4. The first available translation.

A localized field can also be a plain string, which is displayed as-is in every language. Version 1 catalogs remain supported: if a category is not defined in `categories`, the store displays the raw category value.

### Application Fields

- `id`: unique lowercase identifier (e.g. `"gimp"`).
- `name`: display name shown in the store, either a plain string or a localized object.
- `category`: ID of an entry in the root `categories` object, used for grouping and filtering (currently `"browsers"`, `"development"`, `"communication"`, `"office"`, `"multimedia"`, and `"system"`).
- `description`: short description shown in the store UI, as a localized object (e.g. `{"en": "...", "es": "..."}`) or a plain string.
- `icon`: standard freedesktop/KDE icon name (falls back to a generic icon if not installed).
- `type`:
  - `"nixpkgs"`: standard Nixpkgs package. Requires `"attr"` (attribute path in `nixpkgs`, such as `"obsidian"` or `"kdePackages.kdenlive"`). Stored in `extraPackages` inside `/etc/dvilos/local.nix`.
  - `"module"`: `dvilOS`-managed module for services or integrations (such as `firefox`, `docker`, `virt-manager`, `autofirma`, or `grok-bot`). Requires `"moduleId"` matching `modules/apps-catalog.nix`. Stored in `selectedApps` inside `/etc/dvilos/local.nix`.
- `tryAttr` *(optional)*: Nixpkgs attribute used by the **Try** (`nix run`) button. Omit or set to `null` for system services that cannot be launched with `nix run`.

## Adding or Removing an Application

1. Edit `catalog.json` to add, update, or remove an entry.
2. Validate the JSON:
   ```bash
   python3 -m json.tool catalog.json > /dev/null
   ```
3. Commit and push to `main`:
   ```bash
   git add catalog.json
   git commit -m "Update store catalog"
   git push origin main
   ```
