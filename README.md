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
- Test cases: test_results_EN.json (complete, incomplete, empty, unreadable, duplicate, invalid date, French-language file).

Limits

- Fictitious data. The extraction uses simple rules. For varied documents I would add an LLM node (a local model through Ollama, to keep health data in-house) and keep the human check.
- Duplicate detection uses n8n workflow static data, which resets if the workflow is reset. A database would be better in production.

What I tested and changed

- Imported into n8n Cloud and ran it through the webhook test URL.
- Cases tested there: complete file, incomplete file (invoice missing), empty attachment, invalid date (31/02). The duplicate check needs a published workflow, so I have not tested it yet.
- What I changed: the missing-document wording, so the draft reply says "we still need: the invoice" instead of "document: invoice".
- What I noticed: for an empty attachment the status still says "request missing items" although there is no reply to send, and the reply shows codes like invalid_date. I would turn these into plain wording.
- What I would do next: test the duplicate check on a published workflow, then add an LLM node (a local model through Ollama) for loosely structured documents, keeping the human check.
