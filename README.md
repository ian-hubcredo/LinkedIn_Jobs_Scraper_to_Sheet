# LinkedIn Jobs Scrape Task 2

## Overview

This workflow scrapes job listings from a LinkedIn job search URL and stores the results in a Google Sheet. A user submits a LinkedIn search URL through a form, the workflow fetches the page, extracts job details (title, company, location, URL) from the HTML, and appends each listing to a spreadsheet. It provides a quick way to capture LinkedIn job data into a structured format for further analysis or outreach.

## How It Works

```
Form (LinkedIn Job Search URL) -> Fetch LinkedIn page -> Extract job details from HTML (title, company, location, URL) -> Split into individual records -> Store in Google Sheet
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Form Trigger\nLinkedIn Search URL"] --> B["HTTP Request\nFetch LinkedIn Page"]
    B --> C["HTML Extract\nJob Details"]
    C --> D["Split Out\nIndividual Jobs"]
    D --> E["Google Sheets\nStore Listings"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style C fill:#3D5A80,color:#fff
    style E fill:#274C36,color:#fff
```

## Integrations

- **Google Sheets** - Job listing storage

## Setup

1. Import `LinkedIn_Jobs_Scrape_Task_2.json` into your n8n instance.
2. Configure Google Sheets OAuth2 credentials.
3. Update the Google Sheet document ID.
4. Activate the workflow and submit the form with a LinkedIn search URL.
