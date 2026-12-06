# aseprite32-builder

Workflow de GitHub Actions para compilar [Aseprite](https://github.com/aseprite/aseprite) en **32 bits (x86)** para Windows.

Pensado para equipos de 32 bits, incluso con Windows 7 usando una capa de compatibilidad como VxKex.

## Qué hace

- Descarga el código de Aseprite (última release o el tag que elijas).
- Compila Skia (rama `aseprite-m124`) en x86, ya que Aseprite solo ofrece Skia precompilado de 64 bits.
- Compila Aseprite en x86 con runtime estático (`/MT`).
- Sube un artefacto con `aseprite.exe` y la carpeta `data`.

## Uso

1. Haz un fork o crea un repositorio con este contenido.
2. Verifica que el workflow esté en `.github/workflows/build.yml`.
3. Ve a **Actions → Build Aseprite latest (x86 / 32-bit) → Run workflow**.
4. Opciones:
   - `tag`: versión de Aseprite (vacío = última release).
   - `skia_branch`: rama de Skia. Debe coincidir con la que pide el `INSTALL.md` del tag (`aseprite-m124` para las versiones actuales, `aseprite-m102` para tags más antiguos).
5. Al terminar, descarga el artefacto desde la página de la ejecución.

La primera ejecución puede tardar más de una hora porque compila Skia. Después se guarda en caché.

## Notas

- `aseprite.exe` necesita la carpeta `data` a su lado.
- Skia x86 asume un procesador con SSE2.
- En Windows 7 las versiones recientes de Aseprite no son compatibles de forma nativa; hace falta algo como VxKex, y no se garantiza que funcione.
- Si el build falla en Skia o en la configuración de Aseprite, revisa que la rama de Skia corresponda al tag y que el runner tenga el Windows SDK que pide `INSTALL.md`.

## Licencia

Los archivos de este repositorio (workflow y documentación) están bajo la licencia MIT, ver [LICENSE](LICENSE).

**Aseprite no está incluido** y tiene su propia licencia (EULA). Compilarlo para uso personal está permitido, pero **no se permite redistribuir los binarios resultantes**. Por eso este repositorio no publica ejecutables: cada persona debe compilar el suyo. Consulta la licencia oficial en el repositorio de Aseprite.

Este proyecto no está afiliado a Igara Studio ni a Aseprite.
