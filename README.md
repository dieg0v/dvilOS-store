# dvilOS Store Catalog

Catálogo curado de aplicaciones para **dvilOS Store**.

La tienda de `dvilOS` descarga `catalog.json` desde la rama `main` de este repositorio (con caché local por si no hay conexión). Cualquier cambio que subas aquí aparecerá automáticamente en **dvilOS Store** al pulsar **Actualizar** sin necesidad de publicar una versión nueva de `dvilOS`.

## Formato de `catalog.json`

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

### Campos de cada aplicación

- `id`: identificador único en minúsculas (por ejemplo `"gimp"`).
- `name`: nombre visible en la tienda.
- `category`: categoría para agrupar y filtrar (por ejemplo `"Navegadores"`, `"Desarrollo"`, `"Comunicación"`, `"Ofimática y utilidades"`, `"Multimedia"`, `"Sistema y virtualización"`).
- `description`: descripción corta en español.
- `icon`: nombre de icono estándar freedesktop/KDE (si no está instalado, la tienda usa un icono genérico).
- `type`:
  - `"nixpkgs"`: paquete estándar de Nixpkgs. Requiere `"attr"` (nombre del atributo en `nixpkgs`, por ejemplo `"obsidian"` o `"kdePackages.kdenlive"`). Se guarda en `extraPackages` de `/etc/dvilos/local.nix`.
  - `"module"`: módulo gestionado por `dvilOS` (para servicios o integraciones como `firefox`, `docker`, `virt-manager`, `autofirma` o `grok-bot`). Requiere `"moduleId"` coincidente con `modules/apps-catalog.nix`. Se guarda en `selectedApps` de `/etc/dvilos/local.nix`.
- `tryAttr` *(opcional)*: atributo de Nixpkgs usado por el botón **Probar** (`nix run`). Usa `null` u omítelo en servicios de sistema que no se pueden probar con `nix run`.

## Añadir o quitar una aplicación

1. Edita `catalog.json` y añade, modifica o elimina la entrada correspondiente.
2. Valida el JSON:
   ```bash
   python3 -m json.tool catalog.json > /dev/null
   ```
3. Haz commit y push a `main`:
   ```bash
   git add catalog.json
   git commit -m "Update store catalog"
   git push origin main
   ```
