# FM Toolkit orchestration

Start the complete local stack with:

```powershell
docker compose up -d
```

The stack includes Ollama and defaults to `qwen2.5:3b` for local AI features. On the first start, the `ollama-model` initializer downloads the model before the backend and frontend start. The model is stored in the `fmtoolkit-ollama-data` Docker volume and is reused on later starts.

To select another Ollama model, set `LOCAL_LLM_MODEL` before starting Compose:

```powershell
$env:LOCAL_LLM_MODEL = "qwen2.5:1.5b"
docker compose up -d
```

Ollama is exposed at `http://localhost:11434`; its OpenAI-compatible API is available below `/v1`.
