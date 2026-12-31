
# 📚 AI-Powered Study Automation Using n8n

An AI-powered study material generator built using n8n, Groq AI, Google Sheets, Google Docs, and Google Drive.

This automation transforms a simple topic name into organized study resources, including explanations, quizzes, flowcharts, and interactive flashcards.

## 🚀 Features

- ✅ Automatically detects new topics in Google Sheets.
- 🤖 Generates study material using Groq AI.
- 📖 Creates easy-to-understand explanations with examples.
- 📝 Generates multiple-choice quizzes with answer keys.
- 📊 Creates visual diagrams using Mermaid and Kroki.
- 🧠 Generates interactive HTML flashcards.
- 📁 Automatically creates topic-specific Google Drive folders.
- 📄 Saves explanations and quizzes in Google Docs.
- 🔗 Updates Google Sheets with the generated folder link.
- 🔄 Includes validation and retry handling for AI responses.

## 🛠️ Technologies Used

| Technology            | Purpose                             |
| --------------------- | ----------------------------------- |
| n8n                   | Workflow automation                 |
| Google Sheets         | Topic input and tracking            |
| Groq AI               | AI-powered content generation       |
| GPT-OSS 20B           | Language model                      |
| JavaScript            | Processing and formatting           |
| Google Docs           | Storing explanations and quizzes    |
| Google Drive          | Organizing generated resources      |
| Mermaid               | Diagram generation                  |
| Kroki API             | Converting diagrams into PNG images |
| HTML, CSS, JavaScript | Interactive flashcards              |

## ⚙️ How It Works

### Step 1: Add a Topic

The user enters a new topic in Google Sheets.

### Step 2: Trigger Automation

The Google Sheets Trigger detects the newly added row.

### Step 3: Generate Study Material

The Groq AI model generates:

- A simple explanation of approximately 250 words
- A Mermaid flowchart
- 5 multiple-choice questions
- 10 flashcards

### Step 4: Validate AI Output

A JavaScript node processes the response and checks whether the required sections are present and correctly formatted.

If validation fails, the workflow waits before retrying.

### Step 5: Create Google Drive Folder

A dedicated folder is created using the topic name.

### Step 6: Generate Google Docs

The workflow creates two documents:

1. Topic Explanation
2. Topic Quiz with Answer Key

### Step 7: Generate Diagram

The Mermaid code is converted into a PNG image using the Kroki API.

### Step 8: Generate Interactive Flashcards

JavaScript creates an HTML file containing interactive flashcards.

Users can:

- Flip cards to reveal answers.
- Navigate between flashcards.
- Review important concepts.

### Step 9: Save Resources

All generated files are uploaded to the topic-specific Google Drive folder.

### Step 10: Update Google Sheets

The workflow updates the corresponding Google Sheets row with a link to the generated resources.

## 📁 Generated Folder Structure

Study Automate/
    |
    └── Topic Name/
          |
          ├── Topic Explanation (Google Doc)
          |
          ├── Topic QUIZ (Google Doc)
          |
          ├── diagram.png
          |
          └── flashcards.html

## 📸 Workflow Screenshot

![Study Automation Workflow](workflow.png)

## 🔧 Setup Instructions

1. Install n8n locally or use an existing n8n instance.
2. Import `Study Automation.json` into n8n.
3. Configure Google Sheets OAuth2 credentials.
4. Configure Google Drive OAuth2 credentials.
5. Configure Google Docs OAuth2 credentials.
6. Configure your Groq API credentials.
7. Select your own Google Sheets spreadsheet.
8. Ensure the spreadsheet contains:
   - TOPIC NAME
   - GOOGLE DRIVE
9. Configure the destination Google Drive folder.
10. Activate the workflow.

## 📌 Example

**Input:**

TOPIC NAME: Object-Oriented Programming

**Generated Output:**

- OOP explanation with examples
- OOP multiple-choice quiz
- OOP flowchart
- Interactive OOP flashcards

All resources are stored inside a dedicated Google Drive folder.

## 🎯 Project Purpose

This project was developed to simplify the process of preparing study materials.

Instead of manually creating notes, quizzes, diagrams, and flashcards, students can enter a topic name and let the automation generate organized learning resources.

The project demonstrates practical experience with:

- Workflow automation
- AI integration
- API integration
- JavaScript
- Data processing
- Google Workspace automation
- Error handling

## ⚠️ Important Notes

- Generated AI content should be reviewed for accuracy.
- Google OAuth credentials must be configured individually.
- The workflow requires internet connectivity.
- HTML flashcards must be opened in a web browser.
- The n8n instance must remain running for automatic execution.

## 👨‍💻 Author

**Muhammad Hussain**

Computer Science Student | FAST-NUCES

Interested in Backend Development, AI Integration, and Workflow Automation.
