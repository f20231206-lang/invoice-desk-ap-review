# Invoice Desk

**Scan the demo inbox:** select Scan 6 new invoices on Overview. The app reads six synthetic supplier email attachments, saves the outcomes and flags the changed duplicate. Open Inbox to inspect the messages, results and exception queue. Check for new mail again: no repeat runs. Simulate 3 arrivals to test the next scan. This is a simulated mailbox, not a Gmail connection.

**Start with Run six-invoice demo** on Overview. See why two bills with the same reference differ by $100. Select **Excess charge**, expand the amount simulator and compare **5% over** with **One cent over limit**. Demo outcomes and notes are temporary. In the regular Exceptions view, follow-up notes persist in this browser and never change a decision.

[Open the live review desk](https://f20231206-lang.github.io/invoice-desk-ap-review/) · [Download practice invoices](https://f20231206-lang.github.io/invoice-desk-ap-review/practice.zip)

Choose **Review invoice** to run a prepared example or read a PDF, PNG, JPEG, BMP or WebP. In **Batch review** try the five-row CSV, several invoices, or an EML file with attachments. Confirm the extracted fields against each document. Click any result for evidence and next steps.

This repository hosts the compiled static demo. Its history is stored in this browser, not on a shared server. Keep one tab open during processing. Clearing site storage clears local history. Use only synthetic inputs. The optional company lookup sends a supplier name to GLEIF. Browser OCR and label extraction run without a language model. Optional Qwen inference downloads a model from Hugging Face (491 MB) and depends on browser resources.

Settlement, tax examples, payee references and receipts are illustrative. No employee identity, bank verification or real payments. Operator-only integrations including OpenAI vision belong to the separately configured server version.
