## Quick Overview

This workflow logs daily gold prices in INR from MetalpriceAPI into an n8n Data Table, calculates day-over-day changes, and uses Google Gemini to send Slack alerts for ±1% moves and a weekly trend report.

## How it works

1. Runs every morning at 10:00 to fetch the latest XAU price in INR from MetalpriceAPI.
2. Converts the returned rate into a per-10g gold price and stores it as a new row in an n8n Data Table.
3. Retrieves all saved prices, takes the last two entries, calculates absolute and percentage change, and updates the latest row with these metrics.
4. If the percentage change is ≥ 1% or ≤ -1%, Google Gemini drafts a short alert message and posts it to a Slack channel.
5. Runs weekly at 10:00, fetches all Data Table records, and keeps the most recent seven entries.
6. Aggregates the last seven days of prices and changes, Google Gemini generates a formatted summary report, posts it to Slack, and saves the report text back to the latest Data Table row.

## Requirements to Use This Workflow

- [**n8n account** (Self-hosted or Cloud)](https://n8n.partnerlinks.io/om1efg2qgvwi)
- **MetalpriceAPI** account and API credentials
- **Google Gemini API** credentials for AI-generated alerts and weekly reports
- **Slack** workspace with OAuth credentials for notifications
- An **n8n Data Table** configured to store gold price history and analysis
- Basic understanding of **n8n workflows** for customization and deployment

## Setup

1. Add your MetalpriceAPI credentials (HTTP header auth) and confirm the request parameters (`base=INR`, `currencies=XAU`) match your needs.
2. Create or select an n8n Data Table with columns for `gold_prices`, `price_change`, `percent_change`, and `alert_message`, and update the workflow’s Data Table ID to point to it.
3. Add Google Gemini (PaLM) API credentials for the alert and reporting prompts.
4. Add Slack credentials and set the target channel for both Slack posting steps.
5. Review the schedule triggers (daily and weekly at 10:00) and adjust the timezone/time as needed.

## Need Help?

If you need assistance setting up this workflow, customizing it for your precious metals monitoring strategy, or building advanced AI-powered automation, our team at **WeblineIndia** is here to help.

We can assist you with:

- Workflow setup and customization
- Google Gemini integration and prompt optimization
- MetalpriceAPI integration
- Slack notifications and reporting
- AI-powered market analysis and trend reporting
- Enterprise workflow automation
- Custom n8n workflow development

**Useful Resources:**

- **Contact Us:** https://www.weblineindia.com/contact-us.html
- **n8n Automation Services:** https://www.weblineindia.com/n8n-automation/
- **Process Automation Solutions:** https://www.weblineindia.com/process-automation-solutions.html
- **Hire n8n Developers:** https://www.weblineindia.com/hire-n8n-developers/

Our experts can help you build, customize, and scale intelligent automation workflows tailored to your business requirements.
