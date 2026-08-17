# Local OCR Ingestion Studio (LOIS) - User Guide

A modern, high-performance local document ingestion & OCR application powered by **Ollama Light LLMs & Vision Models** (`gemma4:e4b`, `llama3.2-vision`, `llava`, `qwen2.5:3b`, etc.). 

Features include multi-format drag-and-drop file ingestion, an extensible hardware document scanner interface, AI-powered automatic orientation and mirror-flip correction, and 1-click structured Markdown/JSON data exports.

## 🏗️ System Architecture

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

## 📋 Table of Contents
1. [Prerequisites](#prerequisites)

2. [Quick Start & Control Scripts](#quick-start--control-scripts)
3. [Core Capabilities & How-To Workflows](#core-capabilities--how-to-workflows)
   - [Ingesting Files (PDF, Images, DOCX, TXT)](#1-ingesting-files-pdf-images-docx-txt)
   - [Acquiring Scans from Hardware Scanners](#2-acquiring-scans-from-hardware-scanners)
   - [AI Auto-Orientation & Mirror-Flip Correction](#3-ai-auto-orientation--mirror-flip-correction)
   - [Running Ollama OCR Extraction](#4-running-ollama-ocr-extraction)
   - [Exporting Structured Data](#5-exporting-structured-data)
4. [Supported Models & Modes](#supported-models--modes)
5. [API Endpoints Reference](#api-endpoints-reference)
6. [Troubleshooting & FAQs](#troubleshooting--faqs)

---

## ⚙️ Prerequisites

Make sure the following tools are installed on your machine:
- **Ollama**: Installed from [ollama.com](https://ollama.com) and running locally (`ollama serve`).
- **Python**: 3.10 or higher.
- **Node.js**: v18 or higher with `npm`.

---

## 🚀 Quick Start & Control Scripts

The project includes one-click management scripts in the root directory:

### 1. Start All Services
To start Ollama, verify/pull your model, launch the FastAPI backend (port 8000), and open the React Vite frontend (port 3000):

```bash
# Start with default gemma4:e4b model
./start.sh gemma4:e4b

# Or specify any installed Ollama model
./start.sh llama3.2-vision
```

### 2. Check System Health & Status
To check process PIDs, active TCP listening ports, and installed Ollama models:

```bash
./status.sh
```

### 3. Access URLs
- 🌐 **Frontend App UI**: [http://localhost:3000](http://localhost:3000)
- ⚙️ **FastAPI Backend API**: [http://localhost:8000](http://localhost:8000) (Interactive Swagger Docs: [http://localhost:8000/docs](http://localhost:8000/docs))
- 🦙 **Ollama API**: [http://localhost:11434](http://localhost:11434)

### 4. Stop All Services
To gracefully stop all background processes:

```bash
./stop.sh
```

---

## 📖 Core Capabilities & How-To Workflows

### 1. Ingesting Files (PDF, Images, DOCX, TXT)
1. Open [http://localhost:3000](http://localhost:3000).
2. Drag and drop any supported document into the main dropzone, or click the box to browse your filesystem.
3. Supported formats:
   - **PDF**: Multi-page PDF document (page rasterization & text layer parsing).
   - **Images**: `PNG`, `JPG`, `JPEG`, `WEBP`, `TIFF`, `BMP`.
   - **Office Files**: `DOCX`.
   - **Plain Text**: `TXT`, `MD`, `CSV`, `JSON`, `LOG`.

### 2. Acquiring Scans from Hardware Scanners
1. Click **"Acquire from Scanner"** in the top navigation bar.
2. Select your connected scanner device (supports virtual ADF/Flatbed drivers for testing and eSCL/WebScan REST network scanners).
3. Choose your desired **Resolution** (150 DPI, 300 DPI, or 600 DPI) and **Color Mode** (24-bit Full Color, Grayscale, Monochrome).
4. Click **"Start Document Scan"**. The scanned document will be ingested directly into the canvas.

### 3. AI Auto-Orientation & Mirror-Flip Correction
Documents or photos taken by cameras are often upside down (180°), turned sideways (90°/270°), or mirrored.
- **Automatic AI Correction**: Leave the `🤖 AI Auto-Detect & Fix Image Orientation / Flip before OCR` checkbox enabled. The AI will inspect the page orientation and auto-correct it upright before extracting text.
- **Manual Adjustments**: Use the canvas toolbar buttons above the document preview:
  - **`90°`**: Rotate 90° clockwise.
  - **`180°`**: Turn upside-down pages right-side up.
  - **`Mirror Flip`**: Horizontally un-mirror flipped pages.

### 4. Running Ollama OCR Extraction
1. Select your target **Ollama Model** from the model dropdown in the top header (e.g. `gemma4:e4b`, `llama3.2-vision`, `qwen2.5:3b`).
2. Choose your **Inference Engine Mode**:
   - **Direct Vision OCR**: Sends high-res page image directly to a vision-capable LLM.
   - **Hybrid Text + LLM Clean & Structuring**: Extracts raw OCR text and uses a lightweight LLM to structure and format it.
3. Select an **Extraction Target Preset**:
   - **Clean Markdown & Layout**: Formats headings, tables, bullet points, and key-values.
   - **Structured JSON Schema**: Extracts key-value attributes into valid JSON.
   - **Receipt / Invoice Details**: Extracts vendor, date, line items, subtotal, tax, and grand total.
   - **Executive Summary**: Creates bulleted takeaways and document classifications.
4. (Optional) Toggle **"+ Add Custom Instructions/Prompt"** to specify your own custom prompt schema.
5. Click **"Run Ollama OCR"**.

### 5. Exporting Structured Data
- Use the **Formatted Output** or **Raw Content** tabs to review extracted content.
- Click **"Copy"** to copy markdown text to your clipboard.
- Click **".MD"** or **".JSON"** to download the extracted data as a file.

---

## 🤖 Supported Models & Modes

| Model Type | Examples | Recommended Mode |
| :--- | :--- | :--- |
| **Multimodal Vision Models** | `llama3.2-vision`, `llava`, `moondream2` | **Direct Vision OCR** |
| **Lightweight Text LLMs** | `gemma4:e4b`, `gemma2:2b`, `qwen2.5:3b`, `llama3.2:3b` | **Hybrid Text + LLM Structuring** |

---

## 📡 API Endpoints Reference

The FastAPI backend exposes the following REST endpoints on `http://localhost:8000`:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Service health check and Ollama connectivity status |
| `GET` | `/api/models` | Lists local Ollama models pulled on the system |
| `POST` | `/api/upload` | Ingests and parses document file (`multipart/form-data`) |
| `POST` | `/api/process` | Runs Ollama OCR or hybrid text structuring on a page |
| `POST` | `/api/transform` | Rotates (90°, 180°, 270°) or flips (horizontal) a page image |
| `GET` | `/api/scanners` | Discovers connected physical and virtual scanner devices |
| `POST` | `/api/scanners/scan` | Triggers a scan acquisition session |

---

## ❓ Troubleshooting & FAQs

### Q: Ollama status shows "Ollama Offline" in the UI header.
**Fix**: Ensure Ollama is running on your machine by executing `ollama serve` in a terminal window. Click the refresh icon next to the status badge to update.

### Q: How do I pull a new model into Ollama?
**Fix**: Run `ollama pull <model-name>` in your terminal (e.g. `ollama pull gemma4:e4b` or `ollama pull llama3.2-vision`). Once pulled, click the refresh button in the header.

### Q: The document image is mirrored or upside down.
**Fix**: Ensure the `🤖 AI Auto-Detect & Fix Image Orientation / Flip before OCR` checkbox is checked, or click the **`180°`** or **`Mirror Flip`** buttons in the preview toolbar.
