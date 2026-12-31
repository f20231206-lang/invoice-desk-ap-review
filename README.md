# Invoice Desk

Start with **60-second tour** on Overview. Try **Review invoice → Line mismatch** to see why an exact subtotal can conceal different quantities and prices. The four sample purchase orders have fixed receipt lines. Use **Why this status?** and **Draft a supplier email** to investigate and prepare a correction request. Nothing is sent automatically. Under **Data**, preview rule changes or run the independent 18-PDF practice benchmark. Use only demo payee IDs and synthetic data.

## Current reviewer workflow

Use a fresh browser profile and **Scan 6 new invoices** for a repeatable demo. Review history → select a bill → add a note or choose Approve, Reject or Send back with a reason. Open Audit timeline to compare automatic checks with the human decision. Decisions are recorded only, never payment instructions or sent emails. Approval is blocked for invalid, held, unmatched or over-limit invoices. Reject or send back releases their PO allocation; a corrected reference can be submitted again. The original audit stays visible. Use Data for supplier terms, PO maintenance and JSON backup/restore. Export history and exception CSVs from their filtered lists.

PO totals include Ready, Needs review and reviewer-approved invoices against a matched order. Holds, rejections, returns and duplicates do not consume capacity. Settlement simulations are separate. A $10,000 order allows combined billing through $10,200, not $10,500. INV-001 and INV1 are treated alike per supplier. An alternate number with the same date and amount or a bill over 90 days old needs review unless a stronger rule applies. Payment terms default to Net 30 (UTC), customizable per supplier, invoice or CSV terms column.

**Practice vs. saved reviews:** Each Try a sample run uses a fresh history and the default reference data and policy. Even edits remain in practice until you select Use in workspace or Copy to workspace. Practice decisions do not change saved history. The seeded duplicate still holds. Missing invoice number (Rejected) demonstrates input rejection. Older than 90 days stays 120 days old. File uploads, manual workspace entries and inbox scans still share normal history. For an independent upload, start in a fresh browser profile. Printed dates are from the December 2026 release; the scorecard uses the release date while actual reviews always use the current date.

**Scan the demo inbox:** select Scan 6 new invoices on Overview. The app reads six synthetic supplier email attachments, saves the outcomes and flags the changed duplicate. Open Inbox to inspect the messages, results and exception queue. Check for new mail again: no repeat runs. Simulate 3 arrivals to test the next scan. This is a simulated mailbox, not a Gmail connection.

**Start with Run six-invoice demo** on Overview. See why two bills with the same reference differ by $100. Select **Excess charge**, expand the amount simulator and compare **Upper tolerance** with **One cent over limit**. Demo outcomes and notes are temporary. In the regular Exceptions view, follow-up notes persist in this browser and never change a decision.

[Open the live review desk](https://f20231206-lang.github.io/invoice-desk-ap-review/) · [Download practice invoices](https://f20231206-lang.github.io/invoice-desk-ap-review/practice.zip)

Choose **Review invoice** to run a prepared example or read a PDF, PNG, JPEG, BMP or WebP. In **Batch review** try the five-row CSV, several invoices, or an EML file with attachments. Confirm the extracted fields against each document. Click any result for evidence and next steps.

This repository hosts the compiled static demo. Its history is stored in this browser, not on a shared server. Keep one tab open during processing. Clearing site storage clears local history. Use only synthetic inputs. The optional company lookup sends a supplier name to GLEIF. Browser OCR and label extraction run without a language model. Optional Qwen inference downloads a model from Hugging Face (491 MB) and depends on browser resources.

Settlement, tax examples, payee references and receipts are illustrative. No employee identity, bank verification or real payments. Operator-only integrations including OpenAI vision belong to the separately configured server version.
