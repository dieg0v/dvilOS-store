<p align="center">
  <img src="docs/dvilos-logo.png" alt="dvilOS logo" width="112" height="112" />
</p>

<h1 align="center">dvilOS Store Catalog</h1>

Curated application catalog for **dvilOS Store**, the native software center in [dvilOS](https://github.com/dieg0v/dvilOS).

`dvilOS Store` fetches `catalog.json` directly from the `main` branch of this repository (with a local cache for offline use). Any changes pushed here appear in **dvilOS Store** as soon as you click **Actualizar** — no new `dvilOS` release required.

## `catalog.json` Format

```json
{
  "version": 1,
  "apps": [
    {
      "id": "gimp",
      "name": "GIMP",
      "category": "Multimedia",
      "description": "Editor avanzado de imágenes.",
      "icon": "gimp",
      "type": "nixpkgs",
      "attr": "gimp",
      "tryAttr": "gimp"
    }
  ]
}
```

### Application Fields

- `id`: unique lowercase identifier (e.g. `"gimp"`).
- `name`: display name shown in the store.
- `category`: category used for grouping and filtering (e.g. `"Navegadores"`, `"Desarrollo"`, `"Comunicación"`, `"Ofimática y utilidades"`, `"Multimedia"`, `"Sistema y virtualización"`).
- `description`: short description shown in the store UI.
- `icon`: standard freedesktop/KDE icon name (falls back to a generic icon if not installed).
- `type`:
  - `"nixpkgs"`: standard Nixpkgs package. Requires `"attr"` (attribute path in `nixpkgs`, such as `"obsidian"` or `"kdePackages.kdenlive"`). Stored in `extraPackages` inside `/etc/dvilos/local.nix`.
  - `"module"`: `dvilOS`-managed module for services or integrations (such as `firefox`, `docker`, `virt-manager`, `autofirma`, or `grok-bot`). Requires `"moduleId"` matching `modules/apps-catalog.nix`. Stored in `selectedApps` inside `/etc/dvilos/local.nix`.
- `tryAttr` *(optional)*: Nixpkgs attribute used by the **Probar** (`nix run`) button. Omit or set to `null` for system services that cannot be launched with `nix run`.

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
