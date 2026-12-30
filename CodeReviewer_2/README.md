# 🤖 AI-Powered Code Reviewer | n8n Automation

An **n8n workflow** that monitors Gmail for programming code, uses **Groq AI** to explain and review it, and emails a beginner-friendly report back to you.

## 📸 Workflow Preview

![n8n AI Code Reviewer Workflow](workflow.png)

## ✨ Features

- 📩 Checks Gmail every minute for unread messages.
- 🛡️ Filters messages to reduce unwanted automated replies.
- 🧠 Uses an AI model to determine whether an email contains actual programming code.
- 💻 Returns the original code with helpful comments.
- 📖 Explains the code, its logic, and expected inputs and outputs.
- 🔍 Highlights potential bugs, security concerns, and improvements.
- 📤 Sends the review to a configured Gmail address in plain text.

## 🔄 How It Works

1. **Gmail Trigger:** Checks unread emails every minute.
2. **IF (subject filter):** Skips emails whose subject is `AI-REVIEW-RESULT`.
3. **Groq AI code detection:** Classifies the email body as `YES` (contains code) or `NO` (does not contain code).
4. **IF (code check):** Continues only when the result is `YES`.
5. **Groq AI code review:** Adds comments, explains the program, and suggests improvements.
6. **Gmail Send:** Emails the generated review with the subject `AI-CODE-REVIEW`.

## 🛠️ Tech Stack

- **n8n** for workflow automation
- **Gmail** for email triggering and delivery
- **Groq** for AI inference
- **Basic LLM Chain** nodes for detection and review
- **IF** nodes for conditional routing

## 🚀 Setup

1. Install and run [n8n](https://docs.n8n.io/hosting/installation/).
2. Download [`codeReviewer.json`](codeReviewer.json).
3. In n8n, import the workflow from the JSON file.
4. Configure your own **Gmail OAuth2** credentials in the Gmail Trigger and Gmail Send nodes.
5. Configure your own **Groq API** credentials in both Groq Chat Model nodes.
6. Change the **recipient email address** in the Gmail Send node to your address.
7. **Important:** Set the first IF node's excluded subject to `AI-CODE-REVIEW` so it matches the subject sent by the workflow and helps prevent email loops.
8. Test with an email containing a short code snippet, then activate the workflow.

> **Note:** The imported workflow uses the `allam-2-7b` model. Select an available Groq model suitable for code analysis if needed. AI output can contain mistakes, so review generated code before using it.

## 📁 Repository Structure

```text
AI-Code-Reviewer/
├── README.md
├── codeReviewer.json
└── workflow.png
```

## 🧪 Example

**Input email:** A message containing a C, Python, or JavaScript code snippet.

**Output email:**
- Detected programming language
- Complete code with explanatory comments
- Simple explanation of how it works
- Potential bugs and suggested improvements

## 🔐 Security Notes

- Never commit API keys, OAuth tokens, or personal credentials to GitHub.
- Review exported workflow JSON for personal email addresses or other sensitive information before publishing.
- Avoid emailing confidential source code to third-party AI services without permission.

## 📄 License

Add a license file if you want to specify how others may reuse this project.
