# PDF Q&A Assistant

A command-line assistant that answers questions about a PDF using the Google Gemini API. Answers are grounded in the document and include page citations when the source text provides them.

## What It Does

This tool lets you chat with a PDF from the terminal. It loads a PDF, extracts the text from each page, sends only the document context and your question to Gemini, and returns a concise answer based on that PDF. It also keeps the last four questions and answers during an interactive session so follow-up questions can use the recent conversation context.

For PDFs without extractable text, it uploads the PDF directly to Gemini when the file is 15 MB or smaller. For very large text PDFs, it keeps page 1 and prioritizes pages whose text best matches the question.

## Features

- Extracts text page by page with `pypdf` and marks each section with `[Page N]` citations.
- Supports interactive follow-up questions and one-shot questions.
- Keeps the most recent four Q&A exchanges as conversation context in interactive mode.
- Handles PDFs with little or no extractable text by sending PDF bytes directly to Gemini, for files up to 15 MB.
- For extracted documents larger than 120,000 characters, selects page 1 and the pages with the strongest keyword matches for the question.
- Tries multiple Gemini models if a request is busy or unavailable.
- Performs basic validation for PDF paths, file types, encrypted PDFs, API keys, and network/API errors.

## Requirements

- Python 3.10 or newer
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)
- Internet access

The Python dependencies are listed in `requirements.txt`:

- `httpx`
- `pypdf`
- `python-dotenv`

## Setup

From the `Week6/day-26/pdf-Q&A` directory:

1. Create and activate a virtual environment:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   On macOS or Linux:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

2. Install dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

3. Copy the environment template and add a Gemini API key:

   ```powershell
   Copy-Item .env.example .env
   ```

   ```dotenv
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

   You can also set `GEMINI_API_KEY` in your shell. An optional `GEMINI_MODEL` or `-m`/`--model` value overrides the default model.

## Usage

The script can prompt for a PDF, accept a PDF path as an argument, or answer a single question.

### Interactive mode

Prompt for the PDF path:

```powershell
python pdf_qa.py
```

Load a specific PDF:

```powershell
python pdf_qa.py "C:\path\to\document.pdf"
```

Type `q`, `quit`, or `exit` to leave interactive mode.

### One-shot mode

```powershell
python pdf_qa.py "C:\path\to\document.pdf" -q "What are the payment terms?"
```

### Model override

```powershell
python pdf_qa.py "C:\path\to\document.pdf" -q "Summarize this document" -m gemini-flash-latest
```

## Default Models

If no model override is supplied, the script tries these models in order:

1. `gemini-flash-lite-latest`
2. `gemini-flash-latest`
3. `gemini-3.1-flash-lite-preview`
4. `gemini-3-flash-preview`

Authentication failures stop immediately. Other API or network failures move to the next model.

## How It Works

1. Validates the path and opens the PDF.
2. Attempts to decrypt the PDF if it uses an empty password.
3. Extracts text from every page.
4. Sends the page text or, for scanned PDFs, the PDF bytes to Gemini.
5. Prompts Gemini to answer only from the supplied document and cite page numbers where possible.
6. Returns a clear insufficient-information response when the PDF does not contain enough evidence.

## Limitations

- Scanned PDFs are uploaded directly only when they are 15 MB or smaller.
- Password-protected PDFs with a non-empty password are not supported.
- Very large text PDFs may be truncated to relevant pages; the CLI reports when this happens.
- OCR quality and answer quality depend on the PDF contents and the selected Gemini model.
- Document and question content is sent to the Gemini API.

## Run Tests

```powershell
python -m unittest -v test_pdf_qa.py
``