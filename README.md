# AI Invoice Automation Agent

An end-to-end automation pipeline that turns a photo of a quote into a generated invoice, logs the transaction, and triggers intelligent follow-up sequences, with zero manual input.

## What it does

A user sends a photo of a signed quote, either via a messaging interface or by dropping a file into a monitored cloud folder. From that single action, the pipeline:

- Extracts and interprets the document content using a vision-capable AI model
- Structures the extracted data into a clean, formatted invoice
- Appends the transaction record to a central tracking spreadsheet
- Uploads the generated invoice to cloud storage and logs the access URL
- Monitors payment deadlines and automatically triggers personalized follow-up messages at configured intervals

The system handles both input channels independently, each with its own trigger and processing logic, while feeding into a shared data layer.

## Stack

- **Orchestration:** n8n
- **AI / Vision:** OpenAI API (GPT-4o)
- **Storage & tracking:** Google Sheets, Google Drive
- **Notifications:** Telegram, Gmail
- **Document generation:** Custom JavaScript within the pipeline

## Key design decisions

The pipeline splits into two parallel branches based on input source, then merges at the data layer. Follow-up logic uses date-diff calculations to determine which reminder stage to trigger, supporting multi-step sequences without manual intervention.

No external invoice software is required. The entire generation and delivery process runs inside the workflow.

## Use cases

Built for freelancers, small businesses, and service companies that handle recurring quotes and need to automate the quote-to-cash process without investing in heavy ERP tooling.
