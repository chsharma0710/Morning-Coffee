# ☕ Morning Coffee

**Multi-agent AI tool for Product Managers to better plan their work.**

Morning Coffee is an intelligent productivity suite that leverages multiple AI agents working together to help Product Managers stay organized, prepared, and efficient.

---

## 🤖 Agents

### 1. Meeting Calendar Agent
Analyzes the PM's upcoming week's meetings to create actionable preparation materials.

**Capabilities:**
- Scans upcoming meetings for the next week
- Reviews meeting descriptions and agendas
- Analyzes related emails and correspondence
- Pulls relevant Azure DevOps (ADO) items under configured area paths
- Generates a comprehensive To-Do list for meeting preparation
- Identifies follow-up items from previous meetings

**Output:** Structured preparation tasks sent to the Day Planner Agent

---

### 2. Day Planner Agent
Takes input from the Meeting Calendar Agent and creates an optimized daily schedule.

**Capabilities:**
- Processes To-Do items from Meeting Calendar Agent
- Creates a prioritized task list for the next 2 days
- Automatically blocks calendar with 15-minute slots for each task
- Adds task descriptions to calendar invites for context

**Guardrails:**
- ✅ Respects existing calendar blocks (no double-booking)
- ✅ Honors PM's configured working hours (no off-hours scheduling)
- ✅ Smart slot allocation based on task priority and meeting proximity

---

### 3. Document Reviewer Agent
Provides intelligent document analysis and summarization for faster task execution.

**Capabilities:**
- Identifies documents relevant to each To-Do item
- Locates documents from various sources (SharePoint, OneDrive, Teams, etc.)
- Generates concise summaries of key documents
- Highlights critical information and action items within documents
- Creates reading lists prioritized by relevance

**Output:** Document summaries and links for quick reference

---

### 4. ADO Creator Agent
Streamlines Azure DevOps work item creation based on identified tasks.

**Capabilities:**
- Identifies To-Do items that require ADO work item creation
- Prompts user for confirmation before creating items
- Leverages Document Reviewer output to pre-populate work item content
- Supports various work item types (User Stories, Tasks, Bugs, Features)
- Links related work items automatically

**Workflow:**
1. Detects tasks requiring ADO items
2. Presents user with suggested work item details
3. Incorporates document summaries for rich descriptions
4. Creates work items upon user approval

---

## 🔄 Agent Workflow

```mermaid
graph TD
    A[Meeting Calendar Agent] -->|To-Do List| B[Day Planner Agent]
    A -->|Task Context| C[Document Reviewer Agent]
    B -->|Scheduled Tasks| D[PM's Calendar]
    C -->|Document Summaries| E[ADO Creator Agent]
    E -->|User Approval| F[Azure DevOps]
    
    style A fill:#e1f5fe
    style B fill:#fff3e0
    style C fill:#e8f5e9
    style E fill:#fce4ec
```

---

## ⚙️ Configuration

### Required Setup
- **Calendar Integration:** Microsoft Graph API access for calendar operations
- **Email Access:** Microsoft Graph API for email analysis
- **ADO Connection:** Azure DevOps PAT or service connection with configured area paths
- **Document Access:** SharePoint/OneDrive integration

### Environment Variables
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
ADO_ORGANIZATION=<your-ado-org>
ADO_PROJECT=<your-project>
ADO_AREA_PATH=<configured-area-path>
PM_WORKING_HOURS_START=09:00
PM_WORKING_HOURS_END=18:00
PM_TIMEZONE=America/Los_Angeles
```

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/chsharma0710/Morning-Coffee.git
cd Morning-Coffee

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your configuration

# Run Morning Coffee
python main.py
```

---

## 📁 Project Structure

```
Morning-Coffee/
├── agents/
│   ├── meeting_calendar/    # Meeting Calendar Agent
│   ├── day_planner/         # Day Planner Agent
│   ├── document_reviewer/   # Document Reviewer Agent
│   └── ado_creator/         # ADO Creator Agent
├── integrations/
│   ├── graph_api/           # Microsoft Graph API client
│   ├── ado_client/          # Azure DevOps client
│   └── document_store/      # Document access layer
├── core/
│   ├── orchestrator.py      # Agent orchestration
│   ├── config.py            # Configuration management
│   └── models.py            # Data models
├── tests/
├── main.py
├── requirements.txt
└── README.md
```

---

## 🤝 Contributing

Contributions are welcome! Please read our contributing guidelines before submitting PRs.

---

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

---

## 🙋 Support

For questions or issues, please open a GitHub issue or contact the maintainers.
