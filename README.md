# AI Data Analyst Agent (n8n)

An AI agent built in n8n that reads customer data from Google Sheets, counts unique customers by city, and emails an HTML report through Gmail.

## Workflow

![AI Data Analyst Agent workflow](workflow.png)

1. **Chat Trigger** receives your request.
2. **AI Agent** decides which tools to use.
3. **Google Sheets** tool reads the customer rows.
4. **Gmail** tool sends the city-wise report.

## Tools Used

- n8n
- OpenAI Chat Model
- Simple Memory
- Google Sheets
- Gmail

## Setup

1. In n8n, import `ai-data-analyst-agent.json` using **Import JSON**.
2. Add your OpenAI, Google Sheets and Gmail credentials.
3. In the Google Sheets node, select your spreadsheet and sheet tab.
4. In the Gmail node, set the recipient email.
5. Open the chat and send a request.

## Example Request

> Count the unique customers in each city and email me the report.

## Output

An HTML email with the subject **Customer Analysis Report - City Wise**, listing the number of unique customers per city.

## Note

AI-generated counts can be wrong. Verify them against the sheet before using the report.
