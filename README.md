 # Realtime Voice — Releases

  Repositorio dedicado **solo a binarios** de [Realtime Voice AI](https://github.com/devin-systems/realtimevoice-app).
  El código fuente no vive aquí.

  ## ¿Cómo descargar la app?

  Ve a la sección **[Releases](../../releases)** y descarga el instalador `.exe` de la última versión publicada. Sigue
  las instrucciones del README principal en el repo de la app.

  ## Verificación de integridad

  Cada release incluye en su descripción un bloque YAML con el SHA256 del instalador:

  ```yaml
  version: v0.1.0
  sha256: 7d3f1a...c0
  min_required: v0.0.0
  released_at: 2026-05-14T10:00:00Z
  ```

  Para verificar manualmente el instalador descargado:

  ```powershell
  Get-FileHash RealTimeVoice-Setup-0.1.0.exe -Algorithm SHA256
  ```

  El hash debe coincidir exactamente con el `sha256` del manifest.

  ## Auto-actualización

  La app integrada consulta este repo automáticamente al arrancar y cada 12 horas. Cuando hay una versión nueva, lo
  notifica en la UI. El usuario decide cuándo aplicarla. La verificación de SHA256 es obligatoria — si no coincide, el
  update se cancela.

  ## Política de versionado

  - **Tags semánticos**: `vMAJOR.MINOR.PATCH` (ej. `v0.1.0`)
  - **Pre-releases**: sufijo `-rc1`, `-beta1`, etc. (ej. `v1.0.0-rc1`)
  - **`min_required`** en cada manifest indica la versión mínima soportada — si tu instalación está por debajo, el
  updater forzará actualizar antes de continuar (usado para parches de seguridad)
