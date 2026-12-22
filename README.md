# FluentLab

> AI-assisted English practice, vocabulary and spaced review · Personal learning project

FluentLab helps learners practise graded English grammar, build a personal vocabulary corpus and review flashcards. This repository publishes the project code, **not a public service or production deployment**. It contains no personal data, real vocabulary corpus or private deployment addresses.

## Features

- B1, B2, C1 and C2 practice levels.
- Zero, first, second and third conditionals; both directions of mixed conditionals; inversion and advanced constructions.
- Completion, identification, transformation and tense-discrimination exercises with answers and explanations.
- Vocabulary corpus supporting individual words, infinitives, phrasal verbs, idioms and collocations.
- Definitions, pronunciation when available, examples and grammatical classification.
- Ollama-powered enrichment, vocabulary practice and basic spaced flashcard scheduling.
- Statistics and selected grammar templates integrating corpus vocabulary.

CEFR levels are indicative estimates, not certification. AI output can be inaccurate. The exercise bank is finite and needs pedagogical review.

## Architecture

| Component | Technology | Role |
|---|---|---|
| Interface | HTML, CSS, JavaScript | Lessons, corpus and flashcards |
| Application | Python 3.13 + FastAPI | API, correction and static assets |
| Persistence | SQLite | Vocabulary, attempts and progress |
| Local AI | Ollama + `qwen2.5:1.5b` | Classification, definitions and examples |
| External sources | Free Dictionary API, Datamuse | Lexical information and frequency |

## Run locally

Requires Docker, Docker Compose and Internet access for the initial images, dependencies and model download.

```bash
git clone https://github.com/albertomx2/fluentlab.git
cd fluentlab
docker compose config --quiet
docker compose up -d --build
docker compose logs -f model-init
```

Open [http://localhost:8082](http://localhost:8082). The port binds to `127.0.0.1` only. It is normal for `model-init` to exit after downloading the model. Until inference becomes available, the application may use the dictionary fallback.

```bash
docker compose ps
docker compose logs --tail=50 fluentlab
curl http://localhost:8082/api/ai/status
```

`OLLAMA_URL` and `OLLAMA_MODEL` are defined in `compose.yml`. When changing the model, update the `model-init` download too. Ollama does not publish its port to the host. Inference speed depends on CPU, RAM and GPU; the interface does not require a GPU.

## Data and backups

`fluentlab_data` stores SQLite at `/data/english-lab.db`; `fluentlab_models` stores models. Git excludes database files, backups and environment files.

To copy SQLite without concurrent writes:

```bash
docker compose stop fluentlab
docker compose cp fluentlab:/data/english-lab.db ./fluentlab-backup.db
docker compose start fluentlab
```

Store backups off-device and verify restoration. `docker compose down` preserves volumes; **`docker compose down -v` deletes data**.

## Privacy and security

This version **has no authentication or user isolation**. Visitors share and can change the same corpus. Do not expose it to the Internet with real data before implementing access control. Publishing the source does not publish a private installation; there is no linked demo or automatic deployment.

Local inference does **not** make this a fully offline application: vocabulary requests use Free Dictionary API and Datamuse, and the interface loads Google Fonts. Do not enter confidential information without reviewing those connections.

See [SECURITY.md](SECURITY.md) for sensitive vulnerability reporting.

## Development

`LESSONS` and `EXERCISES` in `app.py` define lessons and exercises. Keep identifiers unique and verify levels, formulas and answers.

```bash
python -m unittest discover -s tests -v
python -m compileall -q app.py
node --check static/app.js
```

Current tests cover the static exercise bank, not the entire interface or inference pipeline. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Roadmap

- Authentication and independent profiles.
- More exercises and pedagogical review of levels.
- Corpus export/import and editable AI results.
- Integration testing and pinned container dependency versions or digests.

## Credits and licensing

[Ideas recovered from the earlier English Trainer](docs/english-trainer-ideas.md) are documented for future work, not implemented features.

[Free Dictionary API](https://dictionaryapi.dev/), [Datamuse](https://www.datamuse.com/api/) and [Ollama](https://github.com/ollama/ollama) have their own terms. Review model licensing before redistribution.

The original code has no declared reuse license yet. A public repository does not automatically grant an open-source license.
