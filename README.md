# Lynch

An Android app for turning loose story ideas into film, YouTube and Shorts projects.

<p>
  <img src="test/features/void/goldens/grid.png" height="420" alt="Infinite Void: a searchable grid of loose story ideas">
  <img src="test/features/beats/goldens/board.png" height="420" alt="Beat board: beats grouped under Act 1, Act 2 and Act 3">
  <img src="test/features/script/goldens/scene.png" height="420" alt="Script editor: a short scene in screenplay format, light theme">
</p>

<sub>Left to right: the idea inbox, the beat board and the script editor. These are reference images from the app's own widget tests, filled with sample data, not photos of a phone.</sub>

Gemini turns rough notes into suggested changes to a project, and they wait for your approval. The exception: when you start a new project from a story idea, its first draft is filled in for you.

## Features

- **Infinite Void**: an inbox of loose ideas. Filter, search and edit them, then send them to a project.
- **AI proposals**: notes you send to an existing project come back as a proposal you review as a diff. Approve, reject or defer it. Approved changes can be undone from the history.
- **Beat board**: beats grouped by story-template slots. Includes built-in and custom templates, and you can switch templates.
- **Script editor**: screenplay format for films, Say/Show columns for YouTube and Shorts.
- **Storyboard**: frames per beat, each with shot details, notes and characters.
- **Characters**: character sheets, a global character pool, and a per-project character map.
- **Shot library**: camera and look references with freely licensed images. You can also fetch a new entry from the web with sources.
- **Export**: Fountain, screenplay PDF, script PDF and story bible PDF.
- **Settings**: switches for each AI feature (global and per project), a Gemini API key and a light theme.
- All data is stored on the device (SQLite via Drift).

## Tech stack

Flutter / Dart, Riverpod, go_router, Drift (SQLite), Gemini REST API, `pdf` and `printing` for export.

## Run locally

Requirements: Flutter SDK (Dart `^3.13.5`) and an Android device or emulator.

1. Copy `.env.json.example` to `.env.json` and add your Gemini API key. You can also enter the key later in the app's Settings.
2. Install dependencies and run the app:

   ```
   flutter pub get
   flutter run --dart-define-from-file=.env.json
   ```

Checks:

```
flutter test
flutter analyze
bash tool/check_boundaries.sh                   # features must not import each other
dart tool/validate_seed.dart assets/seed/<file>.json   # validate a built-in library file
```

The generated Drift files (`*.g.dart`) are committed. Regenerate them with `dart run build_runner build` only after you change tables.

## Docs

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): folder layout and the import rules
- [`docs/DATA_MODEL.md`](docs/DATA_MODEL.md): every table and column
- [`docs/AI_CONTRACT.md`](docs/AI_CONTRACT.md): every Gemini call, with its schema
- [`docs/SEED_SCHEMA.md`](docs/SEED_SCHEMA.md): format of the built-in libraries in `assets/seed/`
- [`design.md`](design.md) and [`story-organizer-functional-spec.md`](story-organizer-functional-spec.md): the design and functional spec

Tags such as `D-17` or `SPK-03` in the docs and code refer to internal planning notes that are not in this repo.

## Credits and licence

Fonts (Literata, Inter, Courier Prime) are under the SIL Open Font License. See `assets/fonts/*-OFL.txt`. Shot images come from Wikimedia Commons, with authors and licences listed in [`assets/seed/sources/images.md`](assets/seed/sources/images.md).

The repository has no licence file yet, so all rights are reserved by default.
