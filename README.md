# Sample PDFs for PDF to Markdown

Fictional documents used to test and demonstrate [PDF to Markdown with OCR and Real Tables](https://apify.com/seomidia/pdf-to-markdown). The companies, people and numbers are invented.

| File | What it shows |
|---|---|
| `invoice.pdf` | Line items in a table with borders |
| `financial-report.pdf` | A table without borders, headings and a table with borders |
| `scanned-contract-pt.pdf` | A slightly crooked scan in Portuguese, read with OCR (set `ocrLanguages` to `por`) |
| `employee-handbook.pdf` | Three pages with tables, for reading page by page |

Result for `invoice.pdf`:

```markdown
# Invoice INV-1042

Fictional document for testing. Bill to: Example Trading Ltd.

| Description | Qty | Unit price | Amount |
| --- | --- | --- | --- |
| Consulting hours | 12 | 80.00 | 960.00 |
| Cloud hosting | 1 | 145.50 | 145.50 |
| Support plan | 3 | 60.00 | 180.00 |
| Total |  |  | 1,285.50 |

Payment is due within 30 days of the invoice date.
```
