# 🤖 AI-Powered Facebook Messenger Bot

<p align="center">
  <strong>Intelligent Customer Conversations with AI Automation</strong>
</p>

<p align="center">
  <a href="https://yasirarafath.com">
    <img src="https://img.shields.io/badge/Portfolio-Yasir%20Arafath-FF6B00?style=for-the-badge" alt="Portfolio"/>
  </a>
  <img src="https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n"/>
  <img src="https://img.shields.io/badge/Meta-Graph%20API-0866FF?style=for-the-badge&logo=meta&logoColor=white" alt="Meta Graph API"/>
  <img src="https://img.shields.io/badge/Google-Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini"/>
</p>

---

## 📌 Project Overview

The **AI-Powered Facebook Messenger Bot** is an intelligent customer communication automation solution built using n8n, Meta Graph API, and Google Gemini.

The system connects Facebook Messenger with an AI Agent to automatically understand incoming customer messages, generate relevant responses, and deliver replies directly through Messenger.

The AI assistant is designed to represent **Yasir Arafath – AI Automation & Business Solutions**, helping potential clients understand available services, explore automation opportunities, and communicate their business requirements.

### ✨ Key Features

- Automated Facebook Messenger message handling.
- Meta Webhook verification and event reception.
- AI-powered conversational responses.
- Google Gemini 3.1 Flash Lite integration.
- Business-focused AI Agent with custom system instructions.
- Automatic message replies through Meta Graph API.
- Multilingual conversation support.
- Customer requirement understanding and lead engagement.
- Website and business contact information sharing.

---

## 🏗️ Workflow Architecture

The automation follows an event-driven workflow connecting Facebook Messenger, n8n, Google Gemini, and Meta Graph API.

```mermaid
flowchart TD
    A["Facebook Messenger"] --> B["n8n Webhook"]
    B --> C{"Request Type"}
    C -->|"GET Verification"| D["IF: Verify Meta Token"]
    D -->|"Valid"| E["Respond with Challenge"]
    C -->|"POST Message Event"| F["AI Agent"]
    G["Google Gemini Chat Model"] --> F
    F --> H["HTTP Request"]
    H --> I["Meta Graph API"]
    I --> J["Messenger Reply"]
```

### ⚙️ Workflow Components

| Component | Function |
|---|---|
| Webhook | Receives Meta verification requests and Messenger events. |
| IF Node | Checks the Meta subscription mode and verification token. |
| Respond to Webhook | Returns the verification challenge on the valid branch. |
| AI Agent | Processes customer messages and generates business-focused responses. |
| Google Gemini Chat Model | Provides AI language generation using Gemini 3.1 Flash Lite. |
| HTTP Request | Sends the generated response to Meta Graph API. |

---

## 🧠 AI Agent Configuration

The AI Agent operates as the official AI Business Assistant of Yasir Arafath.

### Business Identity

- **Name:** Yasir Arafath
- **Profession:** AI Automation & Business Solutions
- **Website:** https://yasirarafath.com
- **Email:** hello@yasirarafath.com

### Supported Business Services

- AI Automation
- AI Agent Development
- Agentic AI
- Workflow Automation
- Business Process Automation
- Application & API Integration
- Cloud Automation
- Social Media Automation
- AI-Powered Business Solutions

### Conversation Guidelines

The AI Agent follows custom instructions to maintain professional and natural customer conversations.

- Responds in the same language as the customer.
- Keeps responses friendly, professional, and concise.
- Asks one question at a time.
- Understands customer problems before suggesting solutions.
- Explains technical concepts in simple language.
- Avoids inventing prices, project timelines, or business guarantees.
- Encourages interested customers to contact the business.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Meta Graph API | Facebook Messenger integration |
| Facebook Messenger | Customer communication platform |
| Google Gemini 3.1 Flash Lite | AI language model |
| n8n AI Agent | Conversational intelligence |
| Webhook | Incoming event handling |
| HTTP Request | API communication |

---

## 📂 Project Resources

Explore the original project resources, technical documentation, workflow screenshots, implementation materials, and demonstration video.

<p align="center">
  <strong>PROJECT DOCUMENTATION & RESOURCES</strong>
  <br/>
  <sub>All project materials are hosted on Google Drive.</sub>
</p>

### 01. Workflow Screenshot

Visual documentation of the complete n8n automation workflow, showing the connected nodes and integration structure.

<p align="center">
  <a href="https://drive.google.com/file/d/1-t064Fi8YdMA_rvWbVDDOELfeWq2EhGR/view?usp=drive_link">
    <img src="https://img.shields.io/badge/VIEW%20WORKFLOW%20SCREENSHOT-FF6B00?style=for-the-badge&logo=google-drive&logoColor=white" alt="View Workflow Screenshot"/>
  </a>
</p>

### 02. Technical Case Study & Implementation Report

Detailed project documentation covering the technical implementation, workflow approach, system configuration, and project execution.

<p align="center">
  <a href="https://docs.google.com/document/d/15weeXE2Vt_qdYb-NukjublGK91R3EgIx/edit?usp=drive_link">
    <img src="https://img.shields.io/badge/VIEW%20TECHNICAL%20CASE%20STUDY-4285F4?style=for-the-badge&logo=googledocs&logoColor=white" alt="View Case Study"/>
  </a>
</p>

### 03. Meta Developer Configuration

Reference screenshot of the Meta Developer platform configuration used for the Facebook Messenger integration.

<p align="center">
  <a href="https://drive.google.com/file/d/168_btlZkd5GhGpSm3N6qZyno_QnTqAx3/view?usp=drive_link">
    <img src="https://img.shields.io/badge/VIEW%20META%20DEVELOPER%20SCREENSHOT-0866FF?style=for-the-badge&logo=meta&logoColor=white" alt="View Meta Screenshot"/>
  </a>
</p>

### 04. n8n Workflow JSON

The workflow export file for reviewing and importing the automation into an n8n instance.

<p align="center">
  <a href="https://drive.google.com/file/d/1zkV8ef-WeZ4eL2EtgdspykvqrliE60EK/view?usp=drive_link">
    <img src="https://img.shields.io/badge/VIEW%20WORKFLOW%20JSON-249E70?style=for-the-badge&logo=n8n&logoColor=white" alt="View Workflow JSON"/>
  </a>
</p>

### 05. Project Demonstration Video

Watch the project demonstration to understand the Messenger bot's functionality and conversational workflow.

<p align="center">
  <a href="https://drive.google.com/file/d/17wfBxwPpkHB7J7y173hiYgW6OF1Ucyp3/view?usp=drive_link">
    <img src="https://img.shields.io/badge/WATCH%20PROJECT%20DEMO-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch Project Demo"/>
  </a>
</p>

---

## 🚀 Setup & Implementation

### Prerequisites

Before implementing this workflow, you will need:

- An n8n instance (self-hosted or cloud).
- A Meta Developer account.
- A Facebook Page.
- A Meta application configured for Messenger.
- A valid Meta Page Access Token.
- A Google Gemini API key.
- A publicly accessible HTTPS webhook URL.

### Installation Steps

**Step 1 — Import Workflow**

1. Download the workflow JSON from the resources section.
2. Open your n8n dashboard.
3. Select Import from File.
4. Import the workflow JSON.
5. Review the imported nodes and connections.

**Step 2 — Configure Google Gemini**

1. Open the Google Gemini Chat Model node.
2. Configure your Google Gemini API credentials.
3. Confirm the Gemini 3.1 Flash Lite model configuration.
4. Connect the model to the AI Agent.

**Step 3 — Configure Meta Webhook**

1. Configure the n8n Webhook URL.
2. Set your own private Meta Verify Token.
3. Configure the verification condition in the IF node.
4. Register the callback URL in your Meta Developer application.
5. Complete Meta webhook verification.

**Step 4 — Configure Messenger API**

1. Configure your Facebook Page Access Token securely.
2. Review the HTTP Request node.
3. Confirm the Meta Graph API endpoint.
4. Verify the recipient ID and AI-generated response mapping.

**Step 5 — Test the Workflow**

1. Activate the configured workflow.
2. Send a test message to your Facebook Page.
3. Check the incoming webhook event in n8n.
4. Verify the AI Agent response.
5. Confirm that the generated reply reaches Messenger.

---

## 🔐 Security Considerations

- Never publish Meta Page Access Tokens or Google Gemini API keys.
- Keep webhook verification tokens private.
- Use n8n credentials or a secure secret-management method.
- Review workflow exports before publishing them.
- Remove private customer information from screenshots and demo recordings.
- Ensure that Google Drive resources have appropriate sharing permissions.

---

## 👨‍💻 About the Developer

<p align="center">
  <strong>Yasir Arafath</strong>
  <br/>
  AI Automation & Business Solutions
  <br/>
  <sub>Building Intelligent Automation for Smarter Businesses.</sub>
</p>

<p align="center">
  <a href="https://yasirarafath.com">
    <img src="https://img.shields.io/badge/WEBSITE-yasirarafath.com-FF6B00?style=for-the-badge" alt="Website"/>
  </a>
  <a href="mailto:hello@yasirarafath.com">
    <img src="https://img.shields.io/badge/EMAIL-Contact%20Me-4285F4?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

---

<p align="center">
  <sub>Designed and developed by Yasir Arafath · 2026</sub>
</p>
