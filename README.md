n8n demo: extract data from attachments and check the file is complete

What it does
1. Webhook: receives the text of an attachment (in real use: Email Trigger + Extract from File).
2. Code node: reads the case number, name, date and amount, and checks the required document (an invoice).
3. It also checks three things that often go wrong:
   - unreadable or empty attachment: sent to a person, no guessing
   - same case received twice: flagged, not processed twice
   - impossible date (for example 31/02): flagged
4. IF node: file complete?
   - yes: "Complete: ready to process"
   - no: "Needs human validation" + a draft reply that lists what is missing
5. JSON response.

Try it
- n8n > Import from file > workflow_attachment_extraction_EN.json > Activate.
- POST to /webhook/check-file with:
  {"sender":"x@example.org","attachment_text":"Case no. 2026-04817\nName: Claire Martin\nDate of care: 12/11/2026\nAmount: 84.50 EUR\nAttached documents: invoice"}
- Test cases and results: test_results_EN.json (7 cases: complete, incomplete, empty, unreadable, duplicate, invalid date, French-language file).

Limits
- Fictitious data. The extraction uses simple rules. For varied documents I would add an LLM node (a local model through Ollama, to keep health data in-house) and keep the human check.
- Duplicate detection uses n8n workflow static data, which resets if the workflow is reset. A database would be better in production.

What I tested and changed (to complete after my own test in n8n)
- Import into n8n: [yes / no, n8n version used]
- Cases tested: [the cases in test_results_EN.json + my own case]
- What I changed: [for example a required document, a new field, the reply text]
- What I would do next: [for example an Ollama node for loosely structured documents]
