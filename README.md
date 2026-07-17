# NekoHub

Catálogo de parches `.neko` para **NekosEmu Pro**. La app lee `nekohub.json` de
este repositorio y ofrece a cada usuario los parches que coinciden con los
juegos de su biblioteca (traducciones, plugins adaptados, fixes).

## Cómo funciona

1. El usuario toca el botón ☁ (NekoHub) en la biblioteca de NekosEmu.
2. La app descarga `nekohub.json` desde este repo (rama `main`).
3. Cruza cada parche con los juegos instalados por **hash de contenido**
   (`targetHash`, coincidencia exacta ✓) o por **nombre** (`target`).
4. El usuario toca "Instalar" → se descarga el `.neko` y se aplica solo.

Actualizas el catálogo editando este JSON. **No hace falta sacar versión nueva
de la app** — los parches aparecen en cuanto guardas el archivo.

## Formato de `nekohub.json`

```json
{
  "version": 1,
  "updated": "2026-07-17",
  "patches": [
    {
      "name": "TCOAAL — Traducción ES",
      "target": "The Coffin of Andy and Leyley",
      "targetHash": "a1b2c3d4-4096",
      "type": "translation",
      "engine": "rpgmmz",
      "author": "NEKOBOT",
      "size": "2.3 MB",
      "url": "https://github.com/NEKOBOT003/nekohub/releases/download/v1/tcoaal_es.neko",
      "description": "Traducción completa al español neutro."
    }
  ]
}
```

### Campos

| Campo | Obligatorio | Descripción |
|---|---|---|
| `name` | ✅ | Título visible del parche. |
| `target` | ✅ | Nombre EXACTO del juego como aparece en la biblioteca del usuario. |
| `url` | ✅ | Enlace directo de descarga del `.neko` (usa Releases, ver abajo). |
| `targetHash` | opcional | `contentHash` del juego para match exacto. Si lo omites, se empareja solo por nombre. |
| `type` | opcional | `translation` 🌐 · `plugin` 🔧 · `fix` 🩹 · otro 📦 (solo cambia el icono). |
| `engine` | opcional | Motor: `rpgmmv`, `rpgmmz`, `renpy`, `tyrano`, `wolf`… (informativo). |
| `author` | opcional | Tu nombre/alias. |
| `size` | opcional | Tamaño legible ("2.3 MB"), solo texto informativo. |
| `description` | opcional | Descripción corta (máx. ~3 líneas visibles). |

## Cómo publicar un parche

1. Crea el `.neko` de parche con **NekoPacker** (modo "Paquete de PARCHE",
   con el nombre del juego destino).
2. Sube el `.neko` como asset de un **Release** de este repo
   (Releases → Draft a new release → arrastra el archivo). Copia el enlace
   "Download" del asset.
3. Añade una entrada a `nekohub.json` con ese `url` y haz commit.
4. Listo — a los usuarios les aparece al abrir NekoHub.

> **Por qué Releases y no la raíz del repo:** los archivos grandes en la rama
> engordan el repo para siempre. Los assets de Release no cuentan para el
> tamaño del repositorio y sirven descargas directas sin límite práctico.

## Match exacto por hash (opcional pero recomendado)

El `contentHash` que usa NekosEmu es `CRC32(primeros 8 KB del ejecutable) + "-" + tamaño del directorio`.
Si dos juegos se llaman igual pero son versiones distintas, el hash los
distingue. Para obtenerlo de un juego concreto, míralo en la base de datos de
la app o pídelo a un usuario de confianza. Si lo dejas en `null`, el match por
nombre funciona bien para la mayoría de casos.
