# Local OCR Ingestion Studio (LOIS)

Intelligent local OCR and document ingestion application using Ollama light LLMs (`gemma4:e4b`, `llama3.2-vision`, `llava`, `qwen2.5`) with document uploading, hardware scanner acquisition, and AI auto-orientation.

![Ollama OCR Studio Dashboard UI](assets/screenshot.png)

Refer to the full [USAGE_GUIDE.md](USAGE_GUIDE.md) for detailed instructions and [enterprise-solution.md](enterprise-solution.md) for the Enterprise IDP comparative study.


## Quick Commands

```bash
# Start all services (Ollama, gemma4:e4b, Backend API, React Frontend)
./start.sh gemma4:e4b

# Check status of running services
./status.sh

# Stop all services
./stop.sh
```

## Access Points
- **Frontend App**: [http://localhost:3000](http://localhost:3000)
- **Backend API Docs**: [http://localhost:8000/docs](http://localhost:8000/docs)
- **Ollama API**: [http://localhost:11434](http://localhost:11434)
