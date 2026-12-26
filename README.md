# Notant

**Official website: [notant.onrender.com](https://notant.onrender.com)** · [Try the sample shelf without signing in](https://notant.onrender.com/static/preview/index.html)

Notant helps students ask questions about **their own course notes**. Choose a subject, add your PDFs or text files, then check the readings you want to study. Notant searches just those files and presents answers as separate cards with citations you can open and check against the original passages.

## Your first study session

1. **Sign in with a verified email.** Create an account and follow the confirmation link, or use the sample shelf above to explore a collection with prepared answers.
2. **Choose or create a subject.** For example, create *Physics* to keep lab notes separate from readings for other classes.
3. **Add your notes.** Drag files onto the **Source shelf** or use the file picker, then click **Save to this browser**. Choosing files only stages them. The website accepts text-based PDFs and UTF-8 `.txt` files, up to **50 MB per file**.
4. **Check the files you want to use.** Use the filename search to find a reading. A file can stay on the shelf without being included in your next question.
5. **Ask and check the evidence.** Open a numbered citation on an answer card to read its supporting passage. PDF citations use the physical page number, which can differ from the number printed on the page.

**Try it:** Save a file called `pendulum-lab.txt` containing `The Cedar pendulum period was 3.7 seconds.` Add it, check it, and ask *“What period did we measure for the Cedar pendulum?”* Look for **3.7 seconds**, then open the citation to verify the measurement. To compare two experiments, add a second lab note and check both files.

## Where your data goes

| Action | What happens |
| --- | --- |
| Sign in | Supabase verifies your email account. The website uses an HTTP-only session cookie; the server holds the session. |
| Save or search notes | PDF text extraction and keyword search run in the browser. IndexedDB stores your subjects, filenames, extracted text and page references for that account. Importing a file does **not** upload the original to Notant, Supabase or Groq. |
| Ask a question | The browser selects up to **five matching passages from checked files**. Notant sends the question, excerpts and source metadata to Groq, which runs `openai/gpt-oss-20b`. The server does not store this as a note library. AI answers can be mistaken: check the cited text. |
| Send feedback | The feedback inbox stores the category, message, account ID, timestamp and review status. It does not attach your notes. The configured administrator can review and reopen submissions, not browse students’ shelves. |

**An account is not a cloud backup.** Return with the same account, browser profile and site address to see your shelf. A different device, private window, cleared site data, or a switch from `localhost` to the official site can give you an empty shelf. Keep your original files. Account scoping is not encryption against someone who can access your browser profile; use separate profiles on shared computers.

## Common questions

- **Why didn’t my note answer the question?** Check that you clicked **Save to this browser** and selected the file. Retrieval matches words rather than meanings, so try a term used in the reading. A scan with no selectable text may need OCR before import.
- **Why is the first visit slow, or why was I signed out?** The free Render service can sleep when idle. A new server process clears sign-in sessions, not your browser shelf or the hosted feedback inbox.
- **Where can I request a feature?** Sign in and use **Feedback & feature requests** in the footer. Please don’t include passwords, API keys or private course material in the message.

## Run the website locally

The hosted app is **FastAPI**, not Streamlit. It serves HTML, CSS, JavaScript and a vendored copy of PDF.js; no frontend build or runtime CDN is required. Use Python **3.11–3.13** (CI uses 3.13). From a terminal on macOS or Linux:

```sh
git clone https://github.com/RakeshKonkimalla/Notant.git
cd Notant
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-web.txt
```

Set the following variables in a local, Git-ignored `.env` or your process environment. Use a development Supabase project for local email flows; don’t change a production redirect to localhost.

| Setting | Purpose |
| --- | --- |
| `APP_BASE_URL` | Exact origin for this instance. Use `http://127.0.0.1:18700` locally and the public HTTPS origin when hosted. |
| `SUPABASE_URL`, `SUPABASE_ANON_KEY` | Supabase project URL and public anon key for authentication. Do not substitute a service-role key. See [email confirmation and password reset setup](AUTH_SETUP.md). |
| `GROQ_API_KEY` | Server-side key for generating answers. Not needed to explore the sample shelf. |
| `NOTANT_ADMIN_USER_ID` | Optional verified Supabase UUID allowed to open `/admin/feedback`. Unset means no administrator. |
| `NOTANT_FEEDBACK_DB` | Optional **local** SQLite path; defaults to `.study-data/feedback.sqlite3`. No PostgreSQL setup is needed for a local preview. |
| `NOTANT_FEEDBACK_DATABASE_URL` | Private PostgreSQL connection string for **hosted feedback**. Render sets `NOTANT_FEEDBACK_BACKEND=postgres`; do not use its ephemeral disk for feedback. |

```sh
python -m uvicorn web.server:app --host 127.0.0.1 --port 18700 --no-access-log
```

Open **http://127.0.0.1:18700**. The welcome page and sample shelf can be explored without live credentials. To test registration and password recovery, allow the exact local URL in your development Supabase project. Disabling Uvicorn access logs keeps one-time email-link tokens out of those logs. Never commit `.env`, database URLs, API keys, or study data.

## Tests and releases

```sh
# From the activated virtual environment
python -m pip install -r requirements-ci.txt
python -m playwright install chromium
python -m pytest -q
python tools/check_web_preview.py
```

The browser check uses synthetic notes, simulated sign-in, and a temporary feedback inbox at desktop and mobile widths. It does not call Groq by default. The separate browser-storage test can use an installed Chrome via `CHROME_BIN`. The PostgreSQL integration tests run when `NOTANT_TEST_POSTGRES_URL` points to a **disposable local PostgreSQL server** with permission to create test databases. Never point it at production.

[GitHub Actions](https://github.com/RakeshKonkimalla/Notant/actions) runs the tests and browser checks on pushes and pull requests. Only `main` is linked to the public Render service, with automatic deployments configured for **after CI checks pass**. The [deployment guide](docs/deploy.md) covers Render, Supabase, first-release checks and rollback; [`render.yaml`](render.yaml) is the service configuration.

## Code map

| Location | Responsibility |
| --- | --- |
| [`web/server.py`](web/server.py), [`web/auth_routes.py`](web/auth_routes.py) | Website entry point, answer and feedback endpoints, sign-in routes and session handling. |
| [`web/static/local-library.js`](web/static/local-library.js) | On-device import, IndexedDB storage and retrieval restricted to checked files. |
| [`study.py`](study.py) | Builds the model request and validates answer cards and citation references. |
| [`web/feedback_store.py`](web/feedback_store.py) | Feedback submission, review state and SQLite/PostgreSQL storage. |
| [`tests/`](tests/), [`tools/check_web_preview.py`](tools/check_web_preview.py) | Automated tests and the desktop/mobile browser walkthrough. |

**Streamlit fallback:** [`app.py`](app.py) is the earlier pilot, not the deployed website. To run it, install `requirements.txt` and run `python -m streamlit run app.py`. Unlike the website, it keeps its library in server-side SQLite (`.study-data/library.sqlite3`, overridable with `STUDY_DB_PATH`). Data is not automatically migrated between the pilot and the browser shelf.
