# 🎓 University Feedback Automation | n8n

A student feedback collection workflow built with **n8n Forms**, **conditional logic**, and **Google Sheets**. Students submit a rating, the workflow assigns a demo discount-eligibility flag, and the response is appended to a spreadsheet.

## 📸 Workflow Preview

![n8n University Feedback workflow: form submission, rating check, eligibility assignment, and Google Sheets append](workflow_1.png)

## ✨ Features

- Collects student name, university ID, university email, and a 1–5 star feedback rating through an n8n form.
- Uses an **IF** node to check whether the rating equals `5-Star`.
- Sets `Discount Eligibility` to `Yes` for `5-Star` and `No` for all other ratings.
- Appends the result to a **Google Sheets** worksheet.

> **Note:** Discount eligibility is a demonstration rule, **not** an official university discount program.

## 🔄 How it works

1. **On form submission:** The student completes the feedback form.
2. **IF:** The workflow checks whether `Feedback` is exactly `5-Star`.
3. **Edit Fields:** The true branch adds `Discount Eligibility = Yes`; the false branch adds `Discount Eligibility = No`.
4. **Append row in sheet:** Both branches save the response to Google Sheets.

### Spreadsheet columns

| Column | Content |
| --- | --- |
| `Name` | Student name |
| `ID` | University ID (`Nu Id` on the form) |
| `Nu Email` | University email |
| `Review` | Selected feedback rating |
| `Discount Eligibility` | `Yes` or `No` |

## 🛠️ Tech stack

- [n8n](https://n8n.io/) for workflow automation and the feedback form
- Google Sheets for response storage
- n8n **IF**, **Edit Fields**, and **Google Sheets** nodes

## 🚀 Run locally

### Prerequisites

- Node.js and npm installed
- n8n installed (`npm install -g n8n`)
- A Google account with access to Google Sheets

### Setup

1. Start n8n in your terminal:
   ```bash
   n8n start
   ```
2. Open `http://localhost:5678`.
3. Create a workflow and select **Import JSON** from the workflow menu.
4. Import [`University Feedback - GitHub.json`](University%20Feedback%20-%20GitHub.json).
5. Create a Google Sheet with these exact header names: `Name`, `ID`, `Nu Email`, `Review`, `Discount Eligibility`.
6. Open **Append row in sheet**, connect your own **Google Sheets OAuth2** credential, and select your spreadsheet and worksheet. Check that each column maps to the corresponding form/eligibility field.
7. Test the workflow with the form's test URL, first with `5-Star` and then another rating. Confirm that each submission creates one row and that the eligibility values are correct.
8. Save and **publish** the workflow when ready to use the production form URL. Your local n8n instance must remain running to receive submissions.

## 📁 Repository files

```text
n8n-university-feedback-automation/
├── README.md
├── University Feedback - GitHub.json
└── workflow.png
```

## 🔒 Privacy and security

- The shared workflow JSON is a **sanitized copy**. It excludes the original spreadsheet identifier, credential reference, and instance metadata.
- Configure your own Google Sheets connection after importing.
- Do not commit API keys, OAuth tokens, or real student responses.
- Treat names, university IDs, and emails as personal information; restrict access to the response spreadsheet.
- The original form currently labels some rating choices `4-Start`, `3-Start`, `2-Start`, and `1-Start`. Consider correcting these to `4-Star`, `3-Star`, `2-Star`, and `1-Star` in the form editor.

## 👨‍💻 Author

**Muhammad Hussain**  
Computer Science Student, FAST-NUCES Karachi
