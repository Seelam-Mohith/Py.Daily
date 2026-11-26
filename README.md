# Daily Python — DSA Practice

A static HTML/CSS/JavaScript interview practice workspace with 24 Python DSA questions.

## Run locally

Open a terminal in this folder and run:

```bash
python -m http.server 8000 --directory dist
```

Then visit http://localhost:8000. On Windows, use `py` instead of `python` if needed.

Serve over HTTP rather than double-clicking index.html, because the app loads questions.json with fetch.

## Files

- dist/index.html: UI, styling, and interactions
- dist/questions.json: question bank and Python solutions
- make.py: regenerates the question bank; its original output path must be adjusted for your PC before running

Progress and drafts use browser localStorage. Use the app's Export progress to back them up.
The editor is a scratchpad and does not execute Python.

No dependencies or build step required. For static hosting, publish the dist folder.
