# System Architecture - Local OCR Ingestion Studio (LOIS)

This document illustrates the complete end-to-end architecture and data flow of the Local OCR Ingestion Studio (LOIS).

---

## 🏗️ Architecture Mermaid Diagram

```mermaid
flowchart TD
    subgraph Client ["Frontend User Interface (React + Vite)"]
        UI_DropZone["Drag & Drop File Upload Component"]
        UI_ScannerModal["Hardware Scanner Acquisition Modal"]
        UI_Preview["Document Viewer & Transform Controls (Rotate/Flip)"]
        UI_ResultViewer["Result Viewer & AI Auto-Orient Toggle"]
        UI_Header["Header & Ollama Model Selector"]
    end

    subgraph API ["Backend Gateway (FastAPI on Port 8000)"]
        EP_Upload["POST /api/upload"]
        EP_Scan["POST /api/scanners/scan"]
        EP_Transform["POST /api/transform"]
        EP_Process["POST /api/process"]
        EP_Models["GET /api/models & GET /api/health"]
    end

    subgraph Services ["Core Backend Services"]
        Parser["DocumentParser (PyMuPDF / PIL / docx)"]
        TransformEngine["Image Transform Engine (Lossless Rotate & Flip)"]
        ScannerMgr["ScannerManager (Mock & eSCL Drivers)"]
        OllamaSvc["OllamaService Orchestrator"]
        AI_Orient["AI Auto-Orient & OSD Detector"]
    end

    subgraph OllamaEngine ["Local Ollama Service (Port 11434)"]
        OllamaAPI["Ollama REST API (http://localhost:11434)"]
        VisionLLM["Multimodal Vision Models (llama3.2-vision, llava)"]
        TextLLM["Lightweight Text Models (gemma4:e4b, qwen2.5)"]
    end

    subgraph Output ["Data Output & Export"]
        MD_Export["Clean Markdown Export (.md)"]
        JSON_Export["Structured JSON Schema (.json)"]
        Clipboard["Clipboard Copy & Raw Text"]
    end

    %% Flow Connections
    UI_DropZone --> EP_Upload --> Parser
    UI_ScannerModal --> EP_Scan --> ScannerMgr --> Parser
    UI_Preview --> EP_Transform --> TransformEngine
    UI_Header --> EP_Models --> OllamaSvc
    UI_ResultViewer --> EP_Process --> OllamaSvc

    OllamaSvc --> AI_Orient
    AI_Orient --> TransformEngine
    OllamaSvc --> OllamaAPI

    OllamaAPI --> VisionLLM
    OllamaAPI --> TextLLM

    OllamaSvc --> UI_ResultViewer
    UI_ResultViewer --> MD_Export
    UI_ResultViewer --> JSON_Export
    UI_ResultViewer --> Clipboard
```

---

## 🔄 Detailed Processing Flow

1. **Ingestion & Parsing**:
   - User drops a file (PDF, PNG, JPG, DOCX, TXT) into `UI_DropZone` or initiates a hardware scan via `UI_ScannerModal`.
   - The file is sent to `POST /api/upload` or `POST /api/scanners/scan`.
   - `DocumentParser` converts PDF pages into 200 DPI PNG images using PyMuPDF (`fitz`), applies EXIF auto-transposition for mobile photos, and caches page previews.

2. **Image Transformation & Preview**:
   - The user can trigger manual transformations (90° Rotation, 180° Upside Down Fix, or Mirror Flip) via `UI_Preview`.
   - `POST /api/transform` processes the image using Pillow and updates the preview canvas in real time.

3. **AI Auto-Orientation & Ollama Extraction**:
   - When the user clicks **"Run Ollama OCR"**, request options are sent to `POST /api/process`.
   - If AI Auto-Orientation is enabled, `OllamaService` executes `AI_Orient` (via Tesseract OSD and/or vision LLM prompt) to detect upside down or mirrored images and automatically corrects them.
   - The request is dispatched to local Ollama (`http://localhost:11434`).
     - **Direct Vision Mode**: Passes the page base64 image to `llama3.2-vision` / `llava`.
     - **Hybrid Text Mode**: Passes raw OCR text to `gemma4:e4b` / `qwen2.5:3b` for structuring and cleaning.

4. **Output Rendering & Export**:
   - Extraction results are rendered in `UI_ResultViewer` with side-by-side Formatted Markdown and Raw JSON views.
   - The user can copy content to clipboard or download `.md` and `.json` files.
