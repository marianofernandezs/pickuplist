# Pick List

Aplicación de escritorio (macOS y Windows) para cargar facturas PDF, extraer productos con parsing determinístico (sin IA) y exportar listas de pickeo Bodega y Local en PDF. Funciona offline y mantiene los datos en memoria mientras está abierta.

## Stack

- Interfaz: PySide6 (Qt)
- Extracción PDF: PyMuPDF + pdfplumber
- Exportación PDF: ReportLab
- Empaquetado: PyInstaller

## Estructura

```
backend/
  app/desktop/     # Ventana PySide6 (main.py) y casos de uso (application.py)
  app/services/    # Extracción, clasificación, consolidación y exportación PDF
  tests/           # Pruebas (pytest + pytest-qt)
scripts/           # Build y validación PyInstaller (macOS y Windows)
.github/workflows/ # Builds PyInstaller en GitHub Actions
docs/              # DESKTOP.md (build y distribución), CANTIDADES.md
```

## Desarrollo

Desde `backend/`:

```sh
uv sync --locked --no-default-groups --extra desktop --group test --python 3.12.13
uv run pick-list
```

Pruebas:

```sh
QT_QPA_PLATFORM=offscreen uv run python -m pytest -q
```

## Empaquetado

- macOS: `./scripts/build-pyinstaller-macos.sh <arm64|x86_64>`
- Windows x64: workflow `desktop-pyinstaller-windows.yml` (o `scripts/package-pyinstaller-windows.py` en Windows)

Requisitos, validación y distribución en [docs/DESKTOP.md](docs/DESKTOP.md). Reglas de cantidades en [docs/CANTIDADES.md](docs/CANTIDADES.md).
