# AI-Powered LinkedIn Post Automation

A scheduled n8n workflow that turns technical topics from Google Sheets into LinkedIn posts. Groq-powered agents draft and edit each post, then a separate validator checks it against the source notes. The workflow publishes only when the draft passes the configured rules and writes the outcome back to the original row.

**Stack** · n8n Cloud · Groq (`openai/gpt-oss-120b` in the export) · Google Sheets · LinkedIn

## How it works

```mermaid
flowchart TD
    A["Schedule and filter Google Sheets"] --> B["Draft, edit, and score with Groq"]
    B --> C{"Pass publishing rules?"}
    C -->|Yes| D["Save review and mark PUBLISHING"]
    C -->|No| E["Save draft and mark REJECTED"]
    D --> F["Publish to LinkedIn"]
    F -->|Success| G["Mark POSTED and save timestamp"]
    F -->|Error| H["Mark FAILED and save error"]
```

1. **Select a topic.** The scheduler reads Google Sheets and keeps rows marked `READY` whose `Scheduled_Date` matches today's date in `Asia/Kolkata`. The Limit node caps how many rows continue per run.
2. **Draft and edit.** The writer uses the topic, reference notes, and optional hashtags. The reviewer revises the draft against the original notes and removes unsupported claims.
3. **Validate before publishing.** A separate Groq call returns structured fields for the score, technical accuracy, unsupported claims, recruiter relevance, recommendation, and feedback. An n8n If node requires a score of at least **85 out of 100**, technical accuracy and recruiter relevance flagged as true, unsupported claims flagged as false, and an `APPROVE` recommendation.
4. **Record the outcome.** Every writeback matches the original row by `Post_ID`. Approved drafts move to `PUBLISHING` before the LinkedIn call. Successful posts receive a timestamp, failed calls receive an error message, and rejected drafts retain their text and review feedback.

## Design decisions

- **Separate generation from the publishing decision.** The writer and editor produce the post text. The validator returns structured fields that the If node can evaluate explicitly.
- **Keep the source and result together.** One Google Sheets row holds the topic, original notes, AI draft, edited draft, score, and publishing outcome. Updating by `Post_ID` keeps each result tied to its source.
- **Make rejection and failure visible.** A rejected draft needs an editorial review. A LinkedIn failure needs an integration check. Distinct statuses make those cases easy to find in the sheet.

## Set up and run

1. Import the sanitized workflow JSON into n8n using **Import from File**.
2. Connect Google Sheets OAuth, a Groq API credential, and LinkedIn OAuth. Select your target spreadsheet, worksheet, and LinkedIn profile in the relevant nodes.
3. Create the sheet headers below. Add a test row with a unique `Post_ID`, `Status` set to `READY`, and today's date in `YYYY-MM-DD` format.
4. For a dry run, disconnect the link from **Save Generated Content** to **Create a post**. Run the workflow manually and inspect the draft, revised post, score, and feedback in the sheet. An approved dry run ends at `PUBLISHING`.
5. Reconnect the publishing branch, reset a reviewed test row to `READY`, and run it against the intended LinkedIn profile. Once you've verified the writeback, set your preferred schedule and activate the workflow.

### Google Sheets schema

| Purpose | Headers |
| --- | --- |
| Identify and schedule the post | `Post_ID`, `Status`, `Scheduled_Date` |
| Supply writing context | `Topic`, `Reference_Notes`, `Hashtags` |
| Save the AI output and review | `AI_Generated_Post`, `AI_Reviewed_Post`, `Quality_Score`, `Quality_Feedback`, `Approval_Status` |
| Record publishing results | `Posted_At`, `Error Message` |

## Demo walkthrough

Use a topic like **Handling API failures in n8n** with reference notes about separating success and error branches. In the execution view, show the writer's draft, the editor's revision, the validator's structured result, and the resulting row update. Use the table below to explain the three possible outcomes.

| Scenario | Expected result |
| --- | --- |
| The draft passes the review and LinkedIn accepts the post | `POSTED` with `Posted_At` |
| The validator returns a score below 85 or another rule fails | `REJECTED` with review feedback |
| The draft passes the review but LinkedIn returns an error | `FAILED` with `Error Message` |

The score reflects the validator's assessment against your reference notes. The publishing branch runs automatically after approval. Review the notes carefully when publishing under your own name.

**Author** · Shaik Mahaboob Vali · [LinkedIn](https://www.linkedin.com/in/mahaboobvalishaik)

[n8n workflow import and export documentation](https://docs.n8n.io/workflows/export-import/)
