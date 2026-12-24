# Aseprite32-builder

Workflow de GitHub Actions para compilar automáticamente [Aseprite](https://github.com/aseprite/aseprite) en **32 bits (x86)** para Windows.

Pensado para equipos de 32 bits que no pueden ejecutar los binarios oficiales (disponibles solo en 64 bits). Probado y funcionando en **Windows 10 Enterprise 2015 LTSB (1507) x86**.

## Qué hace

- Obtiene la última versión estable de Aseprite (o el *tag* específico que indiques).
- Instala LLVM/Clang 18.1.8 y aplica los parámetros necesarios (`is_trivial_abi=false` y `-D_ALLOW_COMPILER_AND_STL_VERSION_MISMATCH`) para evitar conflictos de versión entre Clang y MSVC.
- Compila Skia (`aseprite-m124` por defecto) en arquitectura x86, ya que Aseprite solo ofrece paquetes precompilados de Skia en x64.
- Guarda Skia compilado en la caché de GitHub Actions para acelerar futuras compilaciones.
- Compila Aseprite en 32 bits con runtime estático (`/MT`) para no depender de DLLs externas de Visual C++.
- Empaqueta `aseprite.exe` junto con la carpeta `data` en un artefacto `.zip` listo para descargar.

## Cómo usarlo

1. Haz un **Fork** de este repositorio a tu cuenta de GitHub.
2. Ve a la pestaña **Actions** de tu fork y activa los workflows si GitHub te lo pide.
3. Selecciona **Build Aseprite latest (x86 / 32-bit)** en el panel izquierdo y haz clic en **Run workflow**.
4. Configura las opciones (o déjalas por defecto):
   - **`tag`**: etiqueta de versión de Aseprite (ej. `v1.3.18.7`). Si lo dejas vacío, compilará automáticamente la última *release* oficial.
   - **`skia_branch`**: rama de Skia compatible con el *tag* elegido (`aseprite-m124` para versiones actuales, o `aseprite-m102` para versiones antiguas; revisa el `INSTALL.md` de Aseprite si compilas un *tag* viejo).
5. Cuando el flujo termine en verde, entra en el resumen de la ejecución (**Summary**), baja hasta la sección **Artifacts** y descarga el archivo `aseprite-<version>-x86.zip`.

> **Tiempos estimados:** La primera compilación tarda alrededor de **35–40 minutos** porque compila Skia desde cero. Las ejecuciones posteriores reutilizan la caché de Skia y tardan unos **15–20 minutos** (ten en cuenta que GitHub borra las cachés tras 7 días sin uso).

## Requisitos y compatibilidad

- **Ejecución:** Extrae todo el contenido del `.zip` en una misma carpeta; `aseprite.exe` requiere que la carpeta `data` esté junto a él.
- **Procesador:** Requiere una CPU x86 con soporte **SSE2**.
- **Sistemas operativos:**
  - **Windows 10 x86 (desde 1507 LTSB en adelante):** Funciona de forma nativa.
  - **Windows 7 / 8.1 x86:** Las versiones recientes de Aseprite requieren APIs modernas de Windows y una capa de compatibilidad como **VxKex** (no garantizado). Para soporte nativo en Windows 7 sin capas extra, se recomienda compilar ramas anteriores como `v1.2.40` con su respectiva rama de Skia (`aseprite-m102`).
- **Título `-dev`:** Es normal que la ventana muestre `-dev` junto al número de versión; es el identificador por defecto del código fuente cuando lo compila un usuario en lugar de ser el instalador comercial.

## Licencia y aviso legal

- **Este repositorio:** El código del workflow y la documentación están publicados bajo la **Licencia MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.
- **Aseprite:** Este proyecto **no incluye** código ni binarios de Aseprite. El código fuente de Aseprite está sujeto a su propio [EULA](https://github.com/aseprite/aseprite/blob/main/EULA.txt), el cual permite compilarlo para uso personal, pero **prohíbe redistribuir los ejecutables resultantes**. Por este motivo, este repositorio no publica archivos `.exe` en *Releases*: cada usuario debe ejecutar el workflow en su propio fork para obtener su compilación.

*Este proyecto no está afiliado ni respaldado por Igara Studio ni por Aseprite.*
