# Bright-cart-customer-support
# 🛍️ BrightCart – AI-Powered Customer Support and Automated Escalation System

## 📌 Project Overview

BrightCart is an AI-powered customer support automation system developed using **n8n, Google Gemini AI, Google Sheets, and Gmail**.

The system automatically handles customer queries using an FAQ database. When a customer raises a complaint or reports a complicated issue, the AI Agent identifies the need for human assistance and sends an escalation email to the support team.

The main objective is to reduce manual customer support work, provide quick responses, and ensure that important customer complaints reach human support.

## 🎯 Objectives

- Automate customer support using AI.
- Answer frequently asked questions automatically.
- Retrieve information from Google Sheets.
- Identify complaints and complicated customer issues.
- Send escalation emails through Gmail.
- Reduce manual intervention in customer support operations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini AI | AI-powered customer query processing |
| Google Sheets | FAQ database |
| Gmail | Human support escalation |
| AI Agent | Customer query handling and tool selection |

## ⚙️ System Architecture

The project follows this workflow:

1. **Chat Trigger:** Receives customer messages through the chat interface.
2. **AI Agent:** Understands customer questions and decides how to handle them.
3. **Google Gemini Chat Model:** Provides AI intelligence for processing customer queries.
4. **Google Sheets Tool:** Retrieves relevant answers from the BrightCart FAQ spreadsheet.
5. **Gmail Tool:** Sends escalation emails when customers report complaints or require human assistance.

## 🔄 Workflow

```text
       Customer
          |
          v
      Chat Trigger
          |
          v
       AI Agent
          |
          v
    Google Gemini AI
          |
          v
   Analyze Customer Query
          |
          v
   +---------------------+
   | Can AI answer query?|
   +---------------------+
       /           \
     YES            NO /
       |           COMPLAINT
       v              |
 Google Sheets        v
   FAQ Tool       Gmail Tool
       |              |
       v              v
 AI Sends Answer   Escalation Email
       |              |
       v              v
    Customer     Human Support
```

## 📚 FAQ Database

The project uses a Google Sheets spreadsheet named `BrightCart_FAQ`.

It contains eight frequently asked questions:

| ID | Question | Answer |
|---|---|---|
| 1 | What are your business hours? | We operate from 9 AM to 8 PM. |
| 2 | What is your return policy? | Products can be returned within 7 days. |
| 3 | How can I track my order? | Use the tracking link sent to your registered email. |
| 4 | Do you offer free delivery? | Yes, free delivery is available on orders above ₹999. |
| 5 | What payment methods are accepted? | We accept UPI, debit cards, credit cards and cash on delivery. |
| 6 | How can I contact support? | You can contact our customer support team by email. |
| 7 | Can I cancel my order? | Orders can be cancelled before dispatch. |
| 8 | How long does delivery take? | Standard delivery takes 3–5 business days. |

## 🚀 Key Features

- **Automated Customer Support:** Responds to customer questions through an AI-powered chat interface.
- **FAQ-Based Responses:** Retrieves answers from Google Sheets.
- **Complaint Identification:** Recognizes payment issues, serious complaints, and requests for human assistance.
- **Automated Email Escalation:** Sends customer complaint details to the support email address.
- **Real-Time Interaction:** Allows customers to interact with the AI through chat.

## 🧪 Testing

The following test cases were performed:

### Test Case 1: Normal FAQ Query

**Customer Input:**
"What is your return policy?"

**Expected Output:**
"Products can be returned within 7 days."

**Result:** AI successfully provides the FAQ answer.

### Test Case 2: Customer Complaint

**Customer Input:**
"I was charged twice for my order. I need human assistance."

**Expected Output:**
- AI identifies the payment complaint.
- Gmail sends an escalation email to the support team.
- Customer receives a response indicating that human assistance is required.

**Result:** Complaint escalation email successfully received.

## 🔧 Setup and Installation

### Prerequisites

- n8n account or self-hosted n8n installation.
- Google Gemini API access.
- Google account for Google Sheets.
- Gmail account for sending escalation emails.

### Setup Steps

1. Create a workflow in n8n.
2. Add a Chat Trigger node.
3. Add an AI Agent node.
4. Connect Google Gemini Chat Model to the AI Agent.
5. Create a Google Sheets spreadsheet named `BrightCart_FAQ`.
6. Add the FAQ questions and answers.
7. Connect the Google Sheets Tool to the AI Agent.
8. Configure the Gmail Tool with Gmail credentials.
9. Add escalation instructions to the AI Agent.
10. Save and test the workflow.

## 🔐 Security Considerations

- Keep API keys and credentials private.
- Use secure OAuth authentication for Google services.
- Do not expose customer information publicly.
- Restrict access to the support spreadsheet and Gmail account.

## 🔮 Future Enhancements

- Add conversation memory to remember previous customer messages.
- Capture customer name and email.
- Maintain a complaint history using Google Sheets.
- Add complaint status tracking.
- Introduce customer sentiment analysis.
- Build a customer support analytics dashboard.

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Building AI-powered workflows using n8n.
- Integrating Google Gemini with AI Agents.
- Connecting external tools to AI Agents.
- Retrieving FAQ information using Google Sheets.
- Automating email notifications using Gmail.
- Designing automated customer support workflows.

## 👩‍💻 Project Status

**Completed – Core customer support and email escalation workflow tested successfully.**

## 👤 Author

**Abivarshini B**

Artificial Intelligence and Data Science

## ⭐ Conclusion

BrightCart demonstrates how AI and workflow automation can improve customer support operations. By combining Google Gemini, n8n, Google Sheets, and Gmail, the system provides automated responses to common questions while ensuring that complicated customer issues are forwarded to human support.

