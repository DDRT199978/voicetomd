# voicetomd

Whisper wrapper that outputs timestamped markdown

## Install

```bash
pip install -r requirements.txt
# needs ffmpeg installed
```

## Examples

```bash
python transcribe.py meeting.mp3
# -> meeting.notes.md
```

## Highlights

- Segments grouped into 5-minute sections
- Batch mode for a folder of recordings
- Outputs markdown with timestamps you can skim
- Local whisper, no API key needed

## Project structure

```text
├── .github/
│   └── dependabot.yml
├── docs/
│   ├── configuration.md
│   ├── faq.md
│   ├── roadmap.md
│   └── usage.md
├── examples/
│   └── quickstart.md
├── .gitignore
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── requirements.txt
└── transcribe.py
```

## Development

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m pytest -q
```

## Acknowledgments

- README structure inspired by popular OSS templates
- Thanks to everyone opening issues with ideas

## License

MIT. Do whatever you want.
