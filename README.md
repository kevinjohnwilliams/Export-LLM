# Export-Control Document Classifier (LLM, few-shot)

A research prototype that uses a quantized **Llama-3-8B** model with **few-shot prompting** to screen
technical documents for export-control (ITAR/EAR) sensitivity, and to generate formatted Excel and
Word review reports. Built as an independent exploration of LLM-based document quality assurance (DQA).

> **Scope & disclaimer.** This is a personal research demonstrator, **not** an official tool of any
> organization, and it implies no endorsement by one. It contains **no export-controlled or proprietary
> data**. The labeled examples used for prompting are **synthetic/illustrative**, and validation uses the
> publicly released **NPR 7150.2D**. If you adapt this for real documents, route any dataset and any public
> release through your organization's export-control / public-release review first.

## How it works

- Loads `meta-llama/Meta-Llama-3-8B-Instruct` with **4-bit quantization** (BitsAndBytes, NF4) so it fits
  on a single ~8 GB GPU.
- Builds a **few-shot prompt** from a small labeled set of controlled / not-controlled examples
  (in-context learning — the model is **not** fine-tuned in this prototype).
- Classifies input text as `CONTROLLED` or `NOT CONTROLLED` with brief reasoning, at low temperature for
  consistency.
- Extracts text from PDFs (`pdfplumber`), chunks it, and classifies each chunk.
- Exports a multi-sheet **Excel** workbook and a formatted **Word** report with per-example results,
  color-coded outcomes, and summary metrics.

## Results (prototype)

- **100% correct** on a 20-example held-out validation set (synthetic).
- **Zero false positives** across sampled chunks of the public **NPR 7150.2D** — i.e., it correctly
  recognized a public NASA document as not controlled.

These are small-scale prototype numbers; see the roadmap for the path to a properly validated model.

## Repository structure

```
export-llm.ipynb     end-to-end prototype: load model, classify, export reports
requirements.txt     Python dependencies
.gitignore           keeps secrets, datasets, and generated reports out of git
data/                (not committed) place your own synthetic CSV and any test PDF here
```

## Setup

1. Python 3.10+ and a CUDA GPU (the 4-bit config targets ~8 GB VRAM).
2. `pip install -r requirements.txt`
3. Request access to Llama 3 on Hugging Face, then set your token as an environment variable
   (the notebook reads `os.environ["HF_TOKEN"]` — **never hardcode a token**):
   - macOS/Linux: `export HF_TOKEN=...`
   - Windows (PowerShell): `setx HF_TOKEN "..."`
4. Put a labeled CSV at `data/` with `text` and `label` columns (`0` = not controlled, `1` = controlled).
   Optionally set `NPR_PDF_PATH` to a PDF to scan (defaults to `data/NPR_7150-2.pdf`).
5. Run the notebook end-to-end; reports are written to the working directory.

## Roadmap

- **Phase 1 — broaden beyond export control** to a fuller DQA pipeline: technical-accuracy verification,
  formatting/structure compliance (figure & table numbering, citation completeness, document structure),
  and metadata/traceability checks (author/affiliation, version control, document lineage).
- **Phase 2 — move from few-shot to a fine-tuned multi-task model** via instruction tuning and multi-task
  learning across the DQA components, with active learning from usage.

## Notes

- No ITAR/EAR-controlled or proprietary content is included in this repository.
- The classifier is prompted **in-context (few-shot)**; it is not fine-tuned in this prototype.

---

**Kevin Williams** — M.S. Artificial Intelligence, University of Michigan
[github.com/kevinjohnwilliams](https://github.com/kevinjohnwilliams)
