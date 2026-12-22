# UPDATES_AllEmuX

Canal de actualizaciones de **allEmu** (Tauri updater + hosting estático en Render).

**Web oficial y descarga: [allemu.vercel.app](https://allemu.vercel.app)**

## Qué va acá

| Archivo | Uso |
|---------|-----|
| `latest.json` | Canal de Windows. También lo consultan los RPM anteriores a 0.2.32-2. |
| `linux-rpm.json` | Canal de Linux x86_64 desde el RPM 0.2.32-2. |
| `releases/` | Artefactos firmados (`.nsis.zip` + `.sig`) **o** enlaces en el JSON a GitHub Releases |
| `TERMS.md` | Condiciones del servicio (enlazadas desde la app de Discord) |
| `PRIVACY.md` | Política de privacidad (enlazada desde la app de Discord) |

No subas núcleos, ROMs ni el código de la app.

## Flujo al publicar una versión

1. En `allEmu_x`, build con `createUpdaterArtifacts` y firma (`TAURI_SIGNING_PRIVATE_KEY`).
2. Copiá el instalador/updater + `.sig` a `releases/` (o a un GitHub Release de este repo).
3. Actualizá el manifiesto de la plataforma con `version`, `notes`, `pub_date`, `url` y `signature`.
   Para Linux usá `linux-rpm.json` y la clave `linux-x86_64-rpm` en `platforms`.
4. `git push` → Render redeploy del Static Site.

## Render

- Tipo: **Static Site**
- Repo: `juaco323/UPDATES_AllEmuX`
- Publish directory: `./`
- URL pública: `https://updates-allemux.onrender.com/latest.json`
- Canal RPM: `https://updates-allemux.onrender.com/linux-rpm.json`

Los RPM 0.2.31 y 0.2.32-1 consultan la misma URL que Windows y requieren instalar
el RPM 0.2.32-2 una vez para pasar al canal de Linux.

Cuando configures el updater en `allEmu_x`:

```json
"plugins": {
  "updater": {
    "endpoints": ["https://updates-allemux.onrender.com/latest.json"],
    "pubkey": "<clave pública minisign>"
  }
}
```

## Formato `latest.json` (Tauri v2)

```json
{
  "version": "0.1.1",
  "notes": "Cambios de esta versión",
  "pub_date": "2026-09-20T00:00:00Z",
  "platforms": {
    "windows-x86_64": {
      "signature": "<contenido del .sig>",
      "url": "https://<tu-servicio>.onrender.com/releases/allEmu_0.1.1_x64-setup.nsis.zip"
    }
  }
}
```
