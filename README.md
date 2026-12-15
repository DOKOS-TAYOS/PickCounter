> [!IMPORTANT]
> **Frozen / unmaintained repository.**
> This project is no longer maintained and is kept online only for its existing Streamlit deployment.

# Pick Counter

Small Python project to count guitar picks in a selected image and export the result as JSON.

**Repository:** [https://github.com/DOKOS-TAYOS/PickCounter](https://github.com/DOKOS-TAYOS/PickCounter) · **Web app:** [https://pick-counter.streamlit.app/](https://pick-counter.streamlit.app/)

## Repository contents

- `src/`: application code
  - `config.py`: constants, paths, color definitions
  - `models.py`: data models (Candidate)
  - `io.py`: image I/O, validation, file dialogs
  - `detection.py`: pick detection (clear/textured backgrounds)
  - `classification.py`: color classification
  - `output.py`: JSON export and console output
  - `core.py`: main orchestration
  - `cli.py`: CLI entry point
- `output/`: generated JSON files
- `install.bat` / `install.sh`: full installation (clone, check deps, setup)
- `setup.bat` / `setup.sh`: environment setup (venv, dependencies)
- `run.bat` / `run.sh`: run the application
- `LICENSE`: MIT license for this project
- `THIRD_PARTY_LICENSES.md`: dependency license summary
- `CITATION.cff`: citation metadata for scholarly use

## Installation and first run

Install Git and Python 3.12. Tkinter is needed for the desktop file dialog.

### Windows PowerShell

```powershell
git clone https://github.com/DOKOS-TAYOS/PickCounter.git
Set-Location PickCounter
.\setup.bat
.\.venv\Scripts\python.exe -m src.pick_counter
```

The last command opens the image picker. You can also use ` .\run.bat ` from the repository directory. To supply an image, replace the path below with an existing JPG or PNG.

```powershell
$image = Read-Host "Full path to your image"
.\.venv\Scripts\python.exe -m src.pick_counter "$image"
.\.venv\Scripts\python.exe -m streamlit run streamlit_app.py
```

### Linux or macOS Bash

```bash
git clone https://github.com/DOKOS-TAYOS/PickCounter.git
cd PickCounter
sh setup.sh
sh run.sh
```

For a file path or Streamlit, use

```bash
read -r -p "Full path to your image: " image
.venv/bin/python -m src.pick_counter "$image"
.venv/bin/python -m streamlit run streamlit_app.py
```

The CLI prints the count and approximate colors. Streamlit prints a local URL; stop its server with Ctrl+C. Setup creates the same `.venv` used by the launchers.

### Preserve earlier results

The CLI writes `output/<image_stem>.json` and overwrites that file if the stem already exists, even when the source image is in a different folder. Before processing another image with the same stem, copy or rename the existing JSON. For example, on PowerShell, replace the example stem with your image stem and choose a new backup name.

```powershell
Copy-Item output/my_image.json output/my_image_previous.json -ErrorAction Stop
```

On Bash

```bash
cp -n output/my_image.json output/my_image_previous.json
```

From Python, after activating the environment, use `from src import counter_picks, counter_picks_from_dialog`. Pass your existing image path to `counter_picks` or call `counter_picks_from_dialog()` to choose a file.

The [hosted web app](https://pick-counter.streamlit.app/) is also linked above.
## Detection backend

The project uses the built-in classical vision pipeline only.

## Supported color labels

The JSON output can currently use:

`black`, `gray`, `white`, `brown`, `red`, `orange`, `yellow`, `green`, `cyan`, `blue`, `purple`, `pink`

## Lint and CI

Run lint locally:

**Windows:**
```batch
.\.venv\Scripts\python.exe -m ruff check .
```

**Linux / macOS:**
```bash
./.venv/bin/python -m ruff check .
```

The repository includes GitHub Actions workflows that run linting, tests, dependency auditing, and dependency review.

## Security

This app is designed for Streamlit Community Cloud and keeps the public deployment simple:

- Uploaded images are limited to 10 MB per file in both `.streamlit/config.toml` and the app code.
- Runtime dependencies are pinned in `requirements.txt` so deployments are reproducible.
- Dependabot is configured for Python dependencies and GitHub Actions in `.github/dependabot.yml`.
- GitHub Actions run linting, `unittest`, `pip-audit`, and dependency review on pull requests.
- CodeQL code scanning is expected to run from GitHub's default setup in the repository Security settings.
- Local Streamlit secrets must go in `.streamlit/secrets.toml`, which is ignored by Git. In Streamlit Community Cloud, add secrets from the app settings instead of committing them.

Recommended GitHub repository security settings:

- Keep Dependabot alerts and Dependabot security updates enabled.
- Keep the dependency graph enabled.
- Keep secret scanning enabled.
- Keep code scanning enabled so CodeQL results appear in the Security tab.

## License

This project is released under the [MIT License](LICENSE).

Runtime dependency licenses for the pinned packages in `requirements.txt` /
`pyproject.toml` are summarized in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

If you use this software in scholarly work, see [CITATION.cff](CITATION.cff).
