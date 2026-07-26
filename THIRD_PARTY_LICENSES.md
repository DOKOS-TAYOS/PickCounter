# Third-Party Licenses

Este proyecto depende de las siguientes librerías de terceros (versiones
pinneadas en `requirements.txt` / `pyproject.toml`):

| Paquete | Versión | Licencia |
| --- | --- | --- |
| numpy | 2.5.1 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 |
| opencv-python-headless | 5.0.0.93 | Apache-2.0 |
| streamlit | 1.59.2 | Apache-2.0 |

## Referencias locales

Tras crear el entorno virtual (`setup.bat` / `setup.sh`), las copias de las
licencias instaladas se encuentran en rutas como:

- `.\.venv\Lib\site-packages\numpy-2.5.1.dist-info\licenses\LICENSE.txt`
- `.\.venv\Lib\site-packages\opencv_python_headless-5.0.0.93.dist-info\LICENSE.txt`
- `.\.venv\Lib\site-packages\opencv_python_headless-5.0.0.93.dist-info\LICENSE-3RD-PARTY.txt`
- `.\.venv\Lib\site-packages\streamlit-1.59.2.dist-info\METADATA` (License-Expression: Apache-2.0)

En Linux/macOS usa `./.venv/lib/python*/site-packages/` en lugar de
`.\.venv\Lib\site-packages\`.

## Nota

`numpy` distribuye varios componentes con distintas licencias; por eso su
expresión de licencia es compuesta. Para redistribución o cumplimiento
estricto, consulta los textos completos incluidos en el entorno virtual.
Las dependencias transitivas de estos paquetes conservan sus propias
licencias upstream.
