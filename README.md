# AI Document Translator

## Project Overview

I built a private Telegram bot for my English–Russian translation work and used it on real assignments. It takes a scanned PDF and returns an editable Word-compatible translation in the same chat. This repository documents the design and a December 2026 test with a fictional invoice.

## Business Problem

A scanned invoice can look perfectly legible while containing no selectable text. For a translator, extracting the words solves only part of the task. Each quantity, unit price and amount still has to sit beside the right description in a document that can be edited before delivery.

## My Role

I designed and implemented the bot independently, used it in my translation practice, and restored it in December 2026. To check the restored workflow, I used synthetic documents and compared the translated output with the source.

## Solution Architecture

The final n8n workflow connects file creation directly to Telegram delivery. After sending the translation, it attempts to remove the source PDF and OCR output objects from cloud storage. The [JSON architecture map](architecture/document-flow.json) lists the steps and connections on this path.

```mermaid
flowchart TD
    A["PDF received in Telegram"] --> B["n8n routes the document and sets the target language"]
    B --> C["Stage PDF in Google Cloud Storage"]
    C --> D["Submit asynchronous OCR to Google Vision AI"]
    D --> E{"OCR complete?"}
    E -->|Pending| F["Wait"]
    F --> E
    E -->|Ready| G["Retrieve OCR output and parse text"]
    G --> H["Split text into chunks"]
    H --> I["Translate chunks into structured HTML with Gemini"]
    I --> J["Join HTML fragments and build editable .doc file"]
    J --> K["Send translated document through Telegram"]
    K --> L["Request deletion of source PDF"]
    L --> M["List OCR output objects and request deletion"]
```

### Explore the workflow in n8n

Download the [n8n preview JSON](architecture/ai-document-translator.preview.json?raw=true) and choose **Import from File** in an empty workflow to inspect the canvas. The preview preserves 32 connected nodes, their positions, routing branches and the OCR polling loop. The original workflow uses Telegram, Cloud Storage, Vision and Gemini. All seven JavaScript Code nodes include their implementation. You can inspect how the OCR parser orders text by page and position, how the workflow groups text for translation, and how it assembles the editable file. The two Switch nodes retain the original message and file-size rules. The If node polls until Vision reports completion. HTTP methods, public Google API paths, request formats, authentication types and response settings are preserved. The bucket name, private Gemini proxy hostname and Telegram access-list IDs are placeholders. The Gemini request includes the full translation prompt, including its instructions for handling financial values, terminology and document structure. The preview omits credential bindings and pinned data, and disables automatic retries on upload and translation. It is intended for inspection only. The JSON structure and connections were checked locally. Import into n8n has not been tested.

## Processing Workflow

1. The translator sends the PDF through Telegram. n8n prepares the document for OCR and uploads it to cloud storage.
2. n8n submits the OCR request, checks its status and retrieves the result once it is ready.
3. The workflow parses the recognized text and splits it for translation. The language model translates the content and reconstructs logical elements such as headings, rows and cells.
4. n8n joins the translated HTML fragments and packages them as a Word-compatible document. The translator receives the file in Telegram and can edit it in Word.

## Technology Stack

n8n coordinates the workflow. Telegram handles file intake and delivery, Google Cloud Storage stages files, Google Vision AI performs OCR, and Gemini translates the recognized text. JavaScript nodes prepare the text and assemble the HTML document.

## Demo

[Watch the 26-second walkthrough (MP4)](demo/invoice-walkthrough.mp4). The Telegram upload leads into a view of the n8n canvas. Close-ups show the OCR status loop and the translation steps before the video returns to the delivered file and compares the invoice totals.

Start with the one-page scan. Then download the translated file and open it in Word. Compare the six line items, the balance due and the spacing in the invoice number. The PDF provided here reproduces the test page with its embedded metadata attachment removed.

[View the synthetic invoice (PDF)](examples/sample-invoice.pdf) · [Download the translated invoice (.doc)](examples/translated-invoice.doc?raw=true)

## Test Results

In the December 2026 test, the English input was a fully rasterized PDF with no extractable text. The bot recognized the text and produced an editable Russian translation. The output contained four HTML tables and all six invoice line items. The amounts matched the scan, including the EUR 546.00 subtotal, EUR 54.60 tax, EUR 100.00 payment and EUR 500.60 balance due.

## Known Limitations

- The output reconstructs logical structure. Table layout, spacing and typography can differ from the scan.
- Translation phrasing may need editorial review. The invoice identifier also changed from `DEMO-INV-082` to `DEMO - INV - 082`.
- The returned `.doc` contains Word-compatible HTML. Native DOCX export is outside the demonstrated workflow.
- In the saved workflow, the HTTP node that downloads the OCR result allows unverified TLS certificates. The preview preserves that setting for inspection.
- The chunking logic groups OCR input items. A single oversized item can exceed the target chunk length.
- These results describe one raster invoice. The project has not undergone large-scale load testing.

## Privacy & Security Considerations

The working bot sends document content through Telegram, Google Cloud services and a language model. The public examples contain fictional organizations, identifiers and payment details. The cleanup branch continues on error, so a successful delivery does not establish that every temporary object was deleted. The architecture map contains descriptive steps and edges only. The original export and operational records remain private.
