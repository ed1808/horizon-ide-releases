# Horizon IDE

> English version: [README](https://github.com/ed1808/horizon-ide-releases/blob/main/README_EN.md)

**Horizon IDE** es un IDE nativo ligero de escritorio (Tauri v2 + Rust + React/TypeScript + Bun) diseñado para combatir la disociación y la parálisis de arranque en proyectos propios mediante micro-misiones y progresión inspirada en *Horizon Zero Dawn* ("El Foco", GAIA, Calderos, Cuellilargos, Esquirlas, Terrenos de Caza y Bobinas).

## Funciones principales (v0.5.0)

- **Bóveda de Datos (PostgreSQL, MariaDB/MySQL y SQLite — 3A/3B/3C completas)**: Vista dedicada en la barra superior con gestor de conexiones locales/globales, **autodetección en 1 clic** desde contenedores Docker y archivos `.sqlite`/`.db`, **grilla editable inline transaccional** (`+ Fila`, doble clic, `NULL`/`AUTO`, borrado, vista previa SQL y rollback automático), **diseñador visual DDL** (`CREATE`/`ALTER`/`DROP TABLE`, columnas, FKs e índices con preview multi-dialecto), **diagrama ER SVG** con zoom y filtro de relaciones, **consola Monaco SQL** (`Ctrl+Enter`) con historial y exportación nativa a **CSV/JSON**.

- **Caldero de Contenedores (Docker)**: Vista dedicada en la barra superior con autodetección de Docker Compose (`up`, `build`, `restart`, `down`), lista de contenedores filtrada por proyecto o global con métricas CPU/RAM, logs, shell PTY interactiva (`docker exec`), plantillas rápidas (PostgreSQL, MariaDB, Redis, Nginx Rootless), **análisis con `docker scout`** (+ asesor local de etiquetas endurecidas cuando el plugin no está instalado) y **modo Rootless / non-root por defecto** con UID/GID adaptado a cada motor.

- **Hoguera (Ritual anti-inercia)**: Resumen directo de GAIA, micro-arranque `<3 min`, botón único **Continuar misión**, **Guardar en Hoguera (Git Diff)** con selección de archivos por checkbox, visor `<DiffEditor>` de Monaco (Lado a lado / Unificado), descarte por archivo y mensaje editable, además de **Exportar / Importar** campañas o respaldos completos entre equipos.
- **Explorador de carpetas y auto-creación**: Al crear una campaña puedes navegar carpetas visualmente o escribir una ruta nueva (Horizon la creará automáticamente).
- **Cabina del Foco**:
  - **Filtro del Foco** (lista enfocada en la misión) + **Pulso completo (`Alt+F`)** con **vista de árbol jerárquico** estilo VS Code (carpetas vacías, colapsar todo, filtro y CRUD completo: crear archivo/carpeta, renombrar y eliminar).
  - **Búsqueda global (`Ctrl+Shift+F`)** con **Buscar y Reemplazar** (mayúsculas, palabra completa, Regex, filtros de inclusión/exclusión, salto directo a línea/columna y reemplazo individual/por archivo/global).
  - **Monaco Editor** offline con temas sincronizados a tu Bobina del Foco (`Ctrl+S` guarda y ejecuta checks pasivos) y acceso rápido a **Git Diff**.
  - **Puente LSP externo** (`src-tauri/src/lsp.rs`) por stdio JSON-RPC para diagnósticos, *hover* y autocompletado en **Rust** (`rust-analyzer`), **Python** (`basedpyright-langserver` / `pyright-langserver` / `pylsp`), **Go** (`gopls`) y **C/C++** (`clangd`), además del soporte nativo de TypeScript/JavaScript/JSON/CSS/HTML.
  - **Terminal PTY** real integrada dentro de la raíz del proyecto.
  - **Terrenos de Caza opcionales**: Cronómetro de sprint sin penalización con medallas *Sol Abrasador* (Oro), *Medio Sol* (Plata) y *Sol Pleno* (Bronce).
  - **Oráculo del Foco** (Pista / Ejemplo / Solución) y **Micro-pulso** ante bloqueos.
- **Soporte multi-proveedor IA (Ajustes del Foco)**: Configuración independiente para **Gemini**, **OpenRouter**, **Anthropic** y **Ollama local** (con autodetección de modelos y prueba de conexión).
- **Mapa GAIA y Editor de Misiones**: Grafo holográfico con niebla de guerra, Cuellilargos, Núcleo GAIA evolutivo, expansión infinita por capítulos y editor completo de condiciones de victoria (`file_exists`, `file_contains` + regex, `command_passes`, `gaia_diff_review`).
- **Árboles de Habilidad**: 3 ramas (*Buscadora*, *Forjadora*, *Cazadora*) con 9 perks reales.
- **Códice y Bobinas del Foco**: Registro histórico de Datapoints, récords de Terrenos de Caza, detección de servidores LSP instalados y 4 Bobinas tribales desbloqueables (*Foco Ancestral*, *Sol Carja*, *Escarcha Banuk*, *Selva Tenakth*).

## Descarga

Descarga la versión más reciente desde la sección [Releases](../../releases/latest) y elige el archivo para tu sistema:

| Sistema | Archivo |
|---|---|
| Windows | `.exe` o `.msi` |
| macOS | Aún sin soporte |
| Linux | `.AppImage`, `.deb` o `.rpm` |

## Instalación

1. Descarga el archivo que corresponde a tu sistema.
2. Ábrelo y sigue los pasos del instalador.
3. Inicia Horizon IDE y abre tu proyecto.

En Linux, si usas `.AppImage`, primero dale permiso de ejecución:

```bash
chmod +x NOMBRE_DEL_ARCHIVO.AppImage
```

## Reporte de errores

¿Encontraste un error? [Crea un Issue](../../issues/new) en este repositorio. Antes, revisa si [ya fue reportado](../../issues).

Incluye esta información:

- **Versión** de Horizon IDE
- **Sistema operativo** y su versión
- **Pasos** para reproducir el error
- **Qué esperabas** que pasara y **qué pasó**
- **Capturas** o videos, si ayudan

Los Issues pueden ser vistos por otras personas: no incluyas contraseñas, claves ni código privado.

## Licencia

Horizon IDE es software propietario; no es de código abierto.

© 2026 Horizon IDE. Todos los derechos reservados.
