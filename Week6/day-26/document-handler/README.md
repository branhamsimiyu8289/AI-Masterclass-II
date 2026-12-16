# Document Handler

The Document Handler is a Python utility for working with PDF and Word documents.
It previews invoice text, analyzes supplier contracts with Gemini, generates a
monthly sales report, and creates a searchable index of PDF invoices.

## What It Does

Running `document-handler.py` performs these tasks in sequence:

- Opens `supplier_invoice.pdf`, prints its page count, and displays a 500-character
  text preview when the file is present.
- Reads `supplier_contract.pdf`, sends its text to Gemini, and prints the party
  names, payment terms, delivery date, and penalties when the contract and a valid
  API key are available.
- Creates `november_report.docx`, a formatted Word report containing prepared-by
  and date details, November sales totals, and a product sales table.
- Reads every PDF in an `invoices` folder and writes `invoice_index.csv` with the
  filename, page count, character count, and a short text preview for each file.

The script skips optional PDF and folder tasks when their input files are missing.

## Requirements

- Python 3
- Internet access for Gemini contract analysis
- A Gemini API key for contract analysis

Install the Python dependencies from this directory:

```bash
python -m pip install -r requirements.txt
```

## Setup

Place `supplier_invoice.pdf` and `supplier_contract.pdf` in this directory when
you want to process them. To index multiple invoices, place the PDF files in an
`invoices` folder in this directory.

Set `GEMINI_API_KEY` in your environment or in a `.env` file only if
`supplier_contract.pdf` is present:

```env
GEMINI_API_KEY=your_api_key_here
```

## Run

```bash
python document-handler.py
```

On Windows, the script can also be run with:

```powershell
python .\document-handler.py
```

Contract analysis tries each configured Gemini model in order until a request
succeeds. A missing API key causes the contract task to stop with an error.
