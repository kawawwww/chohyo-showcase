English | [日本語](README.md)

# Invoice Reader (chohyo)

A tool that reads vendor, date, amounts, and line items from invoice PDFs and images, and exports them to Excel/CSV.
**It runs entirely on your own PC, so the contents of your invoices are never sent outside.**

![Demo](demo.gif)

Note: all invoices shown on screen are fictional data.

> This repository is for introduction only. The source code is not published.
> For deployment inquiries, please contact me via the [Lancers page](https://www.lancers.jp/menu/detail/1361589).

## Features

- Reads fields from PDFs and scanned images and exports them as CSV
- Checks that subtotal, tax, and total are consistent, and **shows only the invoices whose amounts do not match for review**
- Automatically corrects likely misreads and tells you which places were corrected
- Recalculates subtotal, tax, and total from corrected quantities and unit prices
- Works without an internet connection (uses a local LLM)
- Starts with a double-click (no command-line use required)

## How it works

```
Invoice (PDF / image)
  → Text reading (PDF text layer, or OCR if there is none)
  → Field extraction (local LLM, or rules)
  → Correction (make subtotal, tax, and total consistent)
  → Validation (mark invoices that do not match)
  → Review screen (final check by a person)
  → CSV export (for import into accounting software)
```

## Accuracy

Measured per field against the correct answers, using fictional invoices.

| Test set | Content | Reading method | Accuracy |
|---|---|---|---|
| Standard | 20 fictional invoices | Rules only | 93.9% |
| Standard | Same | Local LLM (qwen2.5:7b) | 99.5% (19 of 20 invoices had every field correct) |
| Hard | 8 invoices degraded to look scanned (tilt, blur, low resolution, etc.) | Local LLM (qwen2.5:7b) | 80.8% |

- On the hard set, amounts and line items were 100% correct. The weaker fields were text fields such as vendor name and invoice number, which dropped on the low-resolution and blurred images.
- **These figures are for fictional invoices. Accuracy on real invoices has not been measured.** It depends on the condition and layout of your documents.
- Before deployment, I measure accuracy on the sample invoices you provide and report the results to you.

## Requirements

- Windows 10/11
- When using a local LLM: Ollama (you can choose a model according to the quality and speed you need)

## Deployment flow

1. Consultation and hearing
2. I receive sample invoices and adjust the tool to your layouts (after signing an NDA)
3. Check the reading results (I report the share that was read correctly)
4. One-week free trial
5. Deployment and usage walkthrough

Documents you provide are used only for your project and are deleted after completion.

→ **[Consult me on Lancers](https://www.lancers.jp/menu/detail/1361589)**

## Notes

- This tool is designed so that a person makes the final check.
- Reading accuracy cannot be guaranteed.

## Author

Ren Kawaguchi (radiological technologist and AI engineer). I take on AI development such as image analysis, document (invoice) reading, and local LLMs.

## License

© 2026 Ren Kawaguchi. All rights reserved.
Unauthorized reproduction, redistribution, and commercial use of the text and images in this repository are prohibited.
