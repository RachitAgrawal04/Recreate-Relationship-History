# Relationship Archive

A private, source-traceable archive for exploring a relationship across exported
WhatsApp and Instagram conversations. This repository contains both a
reusable reconstruction toolkit and an in-progress web app.

> **Privacy:** conversation exports and media are personal data. Keep them
> private, do not commit them, and do not publish or upload the archive without
> explicit approval from the people whose messages it contains.

## What’s in this repository

- [`chatgpt_relationship-archive-reconstruction-v3.6/`](chatgpt_relationship-archive-reconstruction-v3.6/)
  contains the portable workflow, parsing and media tools, templates, and
  regression tests for reconstructing an archive. Treat this package as
  read-only while working on the app.
- [`relationship-archive/`](relationship-archive/) contains the project
  workspace: product and architecture docs, ingestion pipeline, progress
  records, and the web app in `frontend/`.
- [`relationship-archive/PROJECT-STATUS.md`](relationship-archive/PROJECT-STATUS.md)
  records the latest project status and known decisions or assumptions.

The web app is under active development. Its current pages are backed by
synthetic fixture data; real normalized conversation data has not yet been
integrated into the interface. See the project status document before assuming
a feature or data source is complete.

## Run the web app

Requirements: Node.js and npm.

```bash
cd relationship-archive/frontend
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The app includes home,
timeline, chapters, conversation, search, memories, analysis, and about pages.

Useful checks, from `relationship-archive/frontend/`:

```bash
npm run lint
npm run build
```

## Ingest conversation exports

The ingestion pipeline is separate from the web app. It requires the original
WhatsApp and Instagram exports in the locations configured near the top of
[`relationship-archive/scripts/ingest.py`](relationship-archive/scripts/ingest.py),
as well as Python 3.10 or later. The source exports are intentionally not
included in this repository.

Once the exports are in place, run from the repository root:

```bash
python3 relationship-archive/scripts/ingest.py
```

The pipeline writes normalized data, media manifests, indexes, reports, and
checkpoints beneath `relationship-archive/`. It does not modify the source
exports. Timezone values in the pipeline are currently assumptions; confirm
them before treating cross-platform timestamps as final. Review the ingestion
report and project decisions before using generated data in the app.

The reconstruction toolkit has its own checks. Run them from its directory:

```bash
cd chatgpt_relationship-archive-reconstruction-v3.6
python3 tools/chat_tools.py --selftest
python3 tools/chat_tools.py --parity
python3 tools/media_tools.py --selftest
python3 tests/test_resume_handoff.py
```

The Instagram stratified-sample test needs an export ZIP:

```bash
python3 tests/test_instagram_stratified_sample.py /path/to/instagram-export.zip --timezone Asia/Kolkata
```

`--parity` also requires Node.js. These toolkit checks are distinct from the
web app lint and build commands.

## Private data and generated files

The root `.gitignore` excludes original exports, normalized message data,
media, indexes, local environment files, and build outputs. Keep that
protection in place. Before committing, inspect `git status --short` and make
sure no private conversation text, media, credentials, or other sensitive
content is staged.

For the data model, architecture, and product requirements, see
[`relationship-archive/docs/`](relationship-archive/docs/). For current
progress and open assumptions, see
[`relationship-archive/PROJECT-STATUS.md`](relationship-archive/PROJECT-STATUS.md).
