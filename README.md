# StudyFlow

A local clinical study specification workspace prototype. It turns synthetic protocol text into editable CRF field candidates and draft SDTM VS mappings with source evidence.

## Run

Install Python 3.10 or newer, then open a terminal in this folder.

```sh
python -m pip install -r requirements.txt
python server.py
```

Open http://127.0.0.1:8765 in your browser. The sample study loads automatically.

## Try the workflow

1. Select **Load protocol** to paste text or choose a TXT or text-based PDF.
2. Select **Extract draft**. The default engine uses deterministic rules for supported vital signs.
3. Open **CRF builder**, **SDTM mapping**, or **Traceability** to inspect candidates.
4. Select **Review** to edit a field and approve it against an exact source passage.
5. Select **Export CSV** to download all candidates and their review status.

## Optional local AI

With Ollama running locally and a model already installed, set the environment variable STUDYFLOW_MODEL to its model name before starting the server. For example, in PowerShell:

```powershell
$env:STUDYFLOW_MODEL = "your-installed-model"
python server.py
```

The local model proposes JSON candidates. Source quotes and test codes receive basic checks. The sample dashboard initially uses the rules engine until you extract a protocol.

## Scope and limitations

This is a demonstration, not a validated clinical system. Supported examples cover systolic and diastolic blood pressure, heart rate, temperature and weight. Rules expect a visit and measurement in the same sentence. PDF extraction supports text PDFs only. The mapping output is a draft specification, not a complete SDTM dataset or a submission-ready CRF. Review against the applicable authorized CDISC standards is necessary. The included test codes are illustrative candidates.

Use synthetic, non-sensitive data. Changes are held in browser memory and are lost on refresh. The local server is intended for a single-user demonstration. No external AI provider is called by default. The optional model receives the entered text through the local Ollama service.

## Demo

Show the sample, load a changed protocol, inspect a source passage, approve a field and export the CSV. Compare the draft with the source during the walkthrough.

## License

MIT. See LICENSE.
