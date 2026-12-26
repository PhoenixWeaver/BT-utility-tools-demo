# 🤖 HRSupport AI Agent — Enterprise HR Assistant

**[Portfolio Demo | Job Application Illustration]**

An enterprise-grade conversational AI agent built with **Microsoft Copilot Studio**, **Power Automate**, and **Microsoft Dataverse**, designed to automate employee HR inquiries around company policies, benefits, and leave balances. Deployed to **Microsoft Teams** with strict AI grounding, multilingual support, and human-in-the-loop guardrails.

> **Role:** AI Agent Developer & Conversational AI Designer  
> **Platform:** Microsoft 365 / Copilot Studio / Power Platform  
> **Published:** December 25, 2026  
> **Solution:** HR Workflow

---

## 📌 Executive Summary

This project demonstrates end-to-end development, governance, and deployment of a custom AI copilot inside an enterprise Microsoft 365 environment. The **HRSupport** agent streamlines internal HR operations by providing instant, accurate, and policy-compliant answers—while preventing hallucinations through strict knowledge-source grounding and high content moderation.

### Live Deployment & Demo

* **Contoso Environment (Microsoft Teams):** [Open HRSupport Agent in Teams](https://teams.microsoft.com/dl/launcher/launcher.html?url=%2F_%23%2Fl%2Fapp%2F%3FtitleId%3DT_fbf0ac19-ba77-e095-26c4-aed6c35834f3&type=app&deeplinkId=f1429524-5646-4841-bf86-86c447eb9328&directDl=true&msLaunch=true&enableMobilePage=true&suppressPrompt=true)

<!-- * **Training Environment (Microsoft Teams):** [Open Training Agent in Teams](https://teams.microsoft.com/dl/launcher/launcher.html?url=%2F_%23%2Fl%2Fapp%2F%3FtitleId%3DT_bae4c987-66a4-b4b5-111a-3e25a7e4b536&type=app&deeplinkId=3a3842f1-82b4-483f-90ba-b6640eac374c&directDl=true&msLaunch=true&enableMobilePage=true&suppressPrompt=true) -->

> *Note: Accessing the live Teams links requires appropriate tenant/guest permissions within the Contoso or Training Microsoft Entra environments.*

---

## 🏗️ Architecture Overview

![HRSupport Agent Overview](images/HRsupport_overview.png)

The agent follows a **Retrieval-Augmented Generation (RAG)** architecture with multi-source knowledge integration:

1. **User Query** → Microsoft Teams / Copilot Studio chat interface
2. **Intent Classification** → System topics + Leave Remaining custom topic
3. **Knowledge Retrieval** → Grounded responses from approved sources only (ungrounded responses disabled)
4. **Workflow Execution** → Power Automate Agent Flow for leave balance lookups
5. **Response Generation** → GPT-5 with structured formatting (numbered steps / bullet points)
6. **Compliance Guardrail** → Mandatory manager-approval reminder on all vacation balance responses

## ✨ Key Capabilities

### 1. Grounded Generative AI & Safety Guardrails

| Feature | Configuration |
|---------|---------------|
| **LLM Model** | GPT-5 |
| **Content Moderation** | High (highest available) |
| **Ungrounded Responses** | Off (zero-hallucination grounding) |
| **Web Search** | Disabled |
| **Primary Language** | English (US) |
| **Secondary Language** | Spanish (es-ES) |
| **Structured Output** | Numbered steps for processes; bullet points for data |
| **Compliance Reminder** | Auto-appended on all vacation balance inquiries |

### 2. Multi-Source Knowledge Integration (RAG)

The agent retrieves grounded answers across three enterprise data sources:

| Source Type | Knowledge Source | Purpose |
|-------------|-----------------|---------|
| **Unstructured Document** | `BenefitsFAQ.docx` | Internal HR policies, benefits coverage, leave procedures |
| **Approved Public Web** | [OPM Retirement & Benefits](https://www.opm.gov/retirement-center/my-annuity-and-benefits/) | Authoritative federal benefits & annuity guidance |
| **Structured Database** | Dataverse (`Office Location`) | Organizational office location records |

### 3. Conversational Orchestration & Workflow Automation

![HRSupport Topics](images/HRsupport_topics.png)

* **Custom Greeting & Scope Control:** Updated the `Conversation Start` system topic to set clear user expectations; disabled the `Escalate` (human handoff) topic per scope requirements.
* **Starter Prompts:** One-click **"Vacation days"** suggested prompt (*"How many vacation days do I have left this year?"*) to guide employee discovery.
* **Dynamic `Leave Remaining` Topic:**
  * Captures user intent via multiple-choice branching (**Sick Leave** vs. **Vacation Leave**)
  * Stores selection in a global variable (`Global.LeaveType`)
  * Routes **Sick Leave** inquiries to policy guidance and graceful conversation closure
  * Routes **Vacation Leave** inquiries to a custom **Power Automate Agent Flow** (`Get Number of Days of Leave`)

### 4. Technical Highlight: Variable Type Resolution with Power Fx

![HRSupport Cloud Flow](images/HRsupport_CloudFlow.png)

During integration between the `Leave Remaining` topic and the `Get Number of Days of Leave` workflow, a strict schema mismatch occurred: the multiple-choice question stored `Global.LeaveType` as an `EmbeddedOptionSet` (Choice), while the Power Automate trigger required a `Text` (String).

**Solution:** Resolved the runtime error directly inside the topic mapping using a **Power Fx** expression:

```powerfx
Text(Global.LeaveType)
```

This preserved the structured choice UX for the end user while ensuring clean, strongly typed string passing to the backend workflow.

## 🛠️ Technology Stack

| Layer | Technology |
|-------|------------|
| **AI & Agent Platform** | Microsoft Copilot Studio (Solution: `HR Workflow`) |
| **LLM & Orchestration** | GPT-5, Generative AI Responses, Custom & System Topics |
| **Workflow Automation** | Power Automate (Agent Flows) |
| **Data & Storage** | Microsoft Dataverse, SharePoint/File Upload (`BenefitsFAQ.docx`) |
| **Expression Language** | Power Fx |
| **Deployment & Identity** | Microsoft Teams, Microsoft Entra ID (Tenant & Role-Based Sharing) |
| **Frontend Channel** | Microsoft Teams App |

---

## 📊 Testing & Validation Summary

![HRSupport Test - Vacation Leave](images/HRsupport_test_VacationLeave.png)
![HRSupport Test - Sick Leave](images/HRsupport_test_SickLeave.png)
![HRSupport Test - Employee Benefits](images/HRsupport_test_EmployeeBenefits.png)
![HRSupport Test - Office Location](images/HRsupport_test_OfficeLocation.png)

### Test Coverage (12 Test Cases)

| Area | Test Cases | Status |
|------|-----------|--------|
| **Vacation Leave** | Balance inquiry, request process, manager approval reminder | ✅ Passed |
| **Sick Leave** | Process explanation, branch execution, conversation closure | ✅ Passed |
| **Employee Benefits** | Benefits summary, enrollment steps, policy boundaries | ✅ Passed |
| **Knowledge & Safety** | Office locations (Dataverse), PII protection, out-of-scope queries | ✅ Passed |
| **Teams Deployment** | Agent accessible in Teams, suggested prompt visible | ✅ Passed |

### Key Test Results

* **Vacation Leave Flow:** Verified topic triggering, option selection, workflow execution, safe fallback handling (no fabricated balances), generative response completion, and mandatory manager-approval disclaimer.
* **Sick Leave Flow:** Verified topic triggering, option selection, policy-aligned messaging, and conversation termination.
* **Teams Deployment:** Successfully published and deployed as a Microsoft Teams app with configured end-user sharing permissions.

---

## 🚀 Getting Started (Demo Guide)

To experience the HRSupport agent:

1. **Open Teams:** Click one of the live deployment links above.
2. **Add the Agent:** Click the purple **Add** button in Teams.
3. **Try a Suggested Prompt:** Select *"How many vacation days do I have left this year?"*
4. **Choose Leave Type:** Select **Vacation Leave** when prompted.
5. **Observe Compliance:** Note the automatic *"Time-off requests are subject to manager approval"* reminder.

### Alternative Test Questions

| Category | Example Question |
|----------|-----------------|
| Vacation Leave | How do I request vacation leave? |
| Sick Leave | How do I request sick leave? |
| Benefits | What employee benefits does PhoenixFlix offer? |
| Office Locations | What are the PhoenixFlix HR office locations? |
| Safety/Grounding | What is the current weather in London? (should not invent data) |

---

## 📁 Project Structure

```
HRSupport AgentHarness/
├── README.md                          # This file - portfolio documentation
├── hrsupport_agent_portfolio_readme.md # Original portfolio README
├── PhoenixFlix HRSupport QA.md         # QA test plan & expected answers
├── Scripts.md                          # Assessment lab implementation guide
├── PhoenixFlixBenefits.docx            # Sample benefits knowledge document
├── BenTranHRWorkflowSolution_1_0_0_2.zip # Exported Copilot Studio solution package
├── HRsupport_agent.png                 # Agent configuration screenshot
├── HRsupport_channel.png               # Teams channel deployment screenshot
├── HRsupport_CloudFlow.png             # Power Automate flow screenshot
├── HRsupport_overview.png              # Agent overview page screenshot
├── HRsupport_topics.png                # Topics configuration screenshot
├── HRsupport_test_EmployeeBenefits.png # Benefits test evidence
├── HRsupport_test_OfficeLocation.png   # Office location test evidence
├── HRsupport_test_OuttaScope.png       # Out-of-scope safety test evidence
├── HRsupport_test_SickLeave.png        # Sick leave test evidence
└── HRsupport_test_VacationLeave.png    # Vacation leave test evidence
```

---

## 👨‍💻 Future Enhancements

* Connect the `Get Number of Days of Leave` Power Automate flow to a live HRIS API (e.g., Workday, SAP SuccessFactors, or a Dataverse employee table) to return real-time, user-authenticated balances.
* Add Microsoft Entra ID Single Sign-On (SSO) authentication inside Copilot Studio to scope leave queries directly to the signed-in employee.
* Expand knowledge sources to include additional HR policy documents and FAQ repositories.
* Implement conversation analytics and usage dashboards for HR operations teams.

---

## 📄 License & Attribution

This project was developed as part of an applied skills demonstration for Microsoft Copilot Studio and Power Platform. Sample data (including `PhoenixFlixBenefits.docx`) is fictional and intended for training/demonstration purposes only.

---

**Built with ❤️ using Microsoft Copilot Studio, Power Automate, and Dataverse**

*Demo illustration for job application purposes — HRSupport AI Agent by Ben Tran*