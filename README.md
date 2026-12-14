# Sports Graphics Generator

Generate football fixture and scorecard graphics from JSON files. The shared
pipeline reads new JSON files from a separate shared folder, renders the
matching graphics, copies them to the shared output folder, and removes source
JSON files from the input queue after successful rendering.

## Folder layout

The project is located at:

```text
/run/media/neon/Private/sports-graphics-generator/
```

The shared working folder is its sibling:

```text
/run/media/neon/Private/shared_folder/
├── input/       # Add new JSON files here
├── output/      # Generated graphics are copied here
```

The shared-folder location is configured by `SHARED_FOLDER_DIR` in the
project-root `.env` file. Its value, `../shared_folder`, is relative to the
project root. An absolute path can be used instead if the shared folder is
elsewhere. If the setting is absent, the pipeline uses the same sibling
`shared_folder` location by default.

The generator keeps its own working folders in the project:

```text
input/          # Local working copies of queued JSON
output/         # Locally generated images
headless/assets/  # Backgrounds, fonts, splashes, and team logos
headless/formats/ # Input examples and output image settings
```

These paths are resolved relative to the project, so the project can be moved
without updating hard-coded paths.

## First-time setup

Run these commands from a terminal:

```bash
cd /run/media/neon/Private/sports-graphics-generator
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r headless/requirements.txt
```

The `.env` file should contain:

```dotenv
SHARED_FOLDER_DIR=../shared_folder
```

The pipeline creates `input/` and `output/` inside the shared folder when they
do not already exist.

## Daily run

1. Put each match JSON file in
   `/run/media/neon/Private/shared_folder/input/`.
2. Run the pipeline:

   ```bash
   cd /run/media/neon/Private/sports-graphics-generator
   source .venv/bin/activate
   python headless/run_shared_pipeline.py
   ```

3. Find generated graphics in
   `/run/media/neon/Private/shared_folder/output/` (`.webp` with the current
   output settings). A source JSON file is removed from `input/` after its
   graphic is successfully generated and copied; files without a new graphic
   remain in `input/` for retry.
4. When finished, leave the virtual environment with `deactivate` (optional).

The pipeline processes every `*.json` file currently in the shared `input/`
folder. It uses temporary local working copies in the project's `input/`
folder and keeps generated images in the project's `output/` folder. After it
generates an image, it overwrites `last_generated.txt` in the project root
(next to this README) with only the local ISO-8601 timestamp, including
timezone. Runs that generate no images leave the previous timestamp unchanged.

## Run without the shared pipeline

To render JSON files placed directly in the project's local `input/` folder,
run:

```bash
cd /run/media/neon/Private/sports-graphics-generator
source .venv/bin/activate
python headless/generator.py
```

This direct command writes generated images to the project's local `output/`
folder and updates `last_generated.txt` in the project root when an image is
generated. It does not copy files to the shared folders or remove the input
JSON.

## Input and assets

- Use the examples in `headless/formats/input_format.json` and
  `headless/formats/input_format.text` as the input schema reference.
- Team logos are selected by `logoName` first, then by a normalized team name.
  Add required image assets using the filename stems listed in
  `headless/assets/team-logos/REQUIRED_LOGOS.md`.
- Football inputs support `imageType` values `fixture` and `scorecard`.
- Output format, dimensions, and quality are configured in
  `headless/formats/output_format.json`.
- Add backgrounds to `headless/assets/background-images/`, fonts to the
  relevant folder under `headless/assets/fonts/`, and team logos to
  `headless/assets/team-logos/`.
- Formula 1 input fields are documented in the input format reference, but
  Formula 1 graphic rendering is not implemented yet.
