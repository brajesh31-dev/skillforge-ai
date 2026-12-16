# SkillForge AI

[**Brajesh Kumar** (@brajesh31-dev)](https://github.com/brajesh31-dev) ? [Repository](https://github.com/brajesh31-dev/skillforge-ai)

Upload a PDF or DOCX CV and select a target role. SkillForge AI extracts skills with supporting evidence and compares them with the role?s core, optional and excluded skills. Chroma indexes seven role profiles and six learning playbooks for retrieval. The roadmap builder uses missing skills and retrieved playbooks. No separate roadmap documents are bundled.

Groq can generate additional career guidance. When enabled, the app sends analysis context to Groq. Use CVs you have permission to process. Skill matching works without an API key.

## Run locally

Use Python 3.11 in a virtual environment. From the repository root, run

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

For local settings, use an untracked .env file or .streamlit/secrets.toml. The first analysis may take longer while the embedding model downloads and the app builds its local .chroma index.

## Deploy on Streamlit Community Cloud

1. Sign in at [share.streamlit.io](https://share.streamlit.io/) and choose **Create app** from GitHub.
2. Select repository `brajesh31-dev/skillforge-ai`, branch `main` and main file `app.py`.
3. In **Advanced settings**, choose Python 3.11. For LLM insights, add a [Groq API key](https://console.groq.com/keys) as a top-level secret in TOML format. Replace the placeholder before deploying.
4. Select **Deploy**. Keep the key out of Git and logs.

```toml
GROQ_API_KEY = "replace-with-your-key"
# Optional overrides shown with their defaults
# GROQ_MODEL = "llama-3.3-70b-versatile"
# EMBEDDING_MODEL = "sentence-transformers/all-MiniLM-L6-v2"
```
