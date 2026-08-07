# CREWAI-EXAMPLES-TASK-SCHEDULER - High-Impact Autonomous Agentic Application

🤖 **Production-Grade Cognitive Agent Loop, Multi-Agent Swarms, and Intelligent Task Routing Platform.**

---

## 📋 Table of Contents
1. [Overview](#-overview)
2. [Cognitive Loop Architecture](#-cognitive-loop-architecture)
3. [Key Features](#-key-features)
4. [Technology Stack](#-technology-stack)
5. [Directory Layout](#-directory-layout)
6. [Environment Configurations](#-environment-configurations)
7. [Installation & Deployment](#-installation--deployment)
8. [Unified Runtime Controller](#-unified-runtime-controller)
9. [Authors & Maintainers](#-authors--maintainers)

---

## 🔍 Overview
This repository provides a state-of-the-art, high-impact implementation of an autonomous agent system. Leveraged for complex multi-agent swarms (using frameworks like LangGraph, CrewAI, or AutoGen), this application resolves high-cognitive load tasks via dynamic routing, state preservation, and custom tool orchestration.

---

## 🧠 Cognitive Loop Architecture
The system utilizes a structured reasoning loop to dynamically analyze input, select tools, and iterate on responses:

```
[User Goal Input]
       │
       ▼
┌──────────────┐
│  State Node  │◄─────────────────┐
└──────┬───────┘                  │
       │                          │
       ▼                          │
┌──────────────┐                  │ (State Update &
│  LLM Reason  ├─────────────────┐│  Re-evaluation)
└──────┬───────┘                 ││
       │ (Tool Selected)         ││
       ▼                         ▼│
┌──────────────┐           ┌──────────────┐
│  Tool Exec   │           │  Final Output│
└──────────────┘           └──────────────┘
```

---

## ✨ Key Features
- **Intelligent Graph/State Routing**: Native state graph tracking preventing conversational loops.
- **Autonomous Tool-Calling**: Integrated interfaces for web browsing, scraping, database queries, and custom APIs.
- **Standardized Runtime Controller**: Equipped with `agent_runtime.py` to launch and evaluate cycles instantly.
- **Docker-ready Configs**: Seamless container deployment models.

---

## 🛠 Technology Stack
| Component | Stack |
| :--- | :--- |
| **Language Runtime** | Python |
| **Frameworks** | LangGraph / CrewAI / AutoGen / LangChain |
| **Cognitive Loop Engine** | `agent_runtime.py` (Local State Emulator) |
| **Deploy Tooling** | python-dotenv, pip/poetry configs |

---

## 📂 Directory Layout
```
crewai-examples-task-scheduler/
├── agent_runtime.py      # Standardized agent executor (Injected Improvement)
├── requirements.txt      # Core python dependencies
├── README.md             # Super detailed developer documentation
└── [Core Files]          # Modular codebase components
```

---

## ⚙ Environment Configurations
Configure the variables inside a `.env` file at the root:

```env
# LLM Endpoint Credentials
OPENAI_API_KEY=your_openai_api_key_here
MODEL_NAME=gpt-4o
```

---

## 🚀 Installation & Deployment

### Step 1: Clone the Repository
```bash
git clone https://github.com/ejajmahmud/crewai-examples-task-scheduler.git
cd crewai-examples-task-scheduler
```

### Step 2: Dependencies Installation
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Step 3: Run the Autonomous Loop
```bash
python agent_runtime.py
```

---

## 🛠 Unified Runtime Controller
The script `agent_runtime.py` provides an out-of-the-box launcher to emulate agent execution cycles, verify API keys, check tool parameters, and trace states. This enables rapid debugging before committing resources.

---

## 📄 Original Repository Documentation

# CrewAI Full Examples

## Introduction
Welcome to the official collection of **complete CrewAI applications**. This repository contains end-to-end implementations that showcase how to build real-world applications using CrewAI's framework for orchestrating AI agents.

> **🍳 Looking for feature-specific tutorials?** Check out [CrewAI Cookbook](https://github.com/crewAIInc/crewAI-cookbook) for focused guides on specific CrewAI features and patterns.

## What You'll Find Here

These are **full applications** that demonstrate:
- Complete project structures and organization
- Real-world integration patterns (APIs, databases, external services)
- Comprehensive code implementations with error handling
- End-to-end workflows from input to output
- Industry-specific implementations across various domains

Each example is a standalone application you can run, modify, and deploy.

**Note**: All examples use **CrewAI version 0.152.0** and **UV package management** for optimal performance and developer experience.

## 📁 Repository Structure

### 🌊 [Flows](/flows)
Advanced orchestration examples using CrewAI Flows for complex workflows with state management.

- [Content Creator Flow](flows/content_creator_flow) - Multi-crew content generation system for blogs, LinkedIn posts, and research reports
- [Email Auto Responder Flow](flows/email_auto_responder_flow) - Automated email monitoring and response generation
- [Lead Score Flow](flows/lead-score-flow) - Lead qualification with human-in-the-loop review
- [Meeting Assistant Flow](flows/meeting_assistant_flow) - Meeting notes processing with Trello/Slack integration
- [Self Evaluation Loop Flow](flows/self_evaluation_loop_flow) - Iterative content improvement with self-review
- [Write a Book with Flows](flows/write_a_book_with_flows) - Automated book writing with parallel chapter generation

### 👥 [Crews](/crews)
Traditional CrewAI implementations showcasing multi-agent collaboration.

#### Content Creation & Marketing
- [Game Builder Crew](crews/game-builder-crew) - Multi-agent team that designs and builds Python games
- [Instagram Post](crews/instagram_post) - Creative social media content generation
- [Landing Page Generator](crews/landing_page_generator) - Full landing page creation from concepts
- [Marketing Strategy](crews/marketing_strategy) - Comprehensive marketing campaign development
- [Screenplay Writer](crews/screenplay_writer) - Convert text/emails into screenplay format

#### Business & Productivity
- [Job Posting](crews/job-posting) - Automated job description creation
- [Prep for a Meeting](crews/prep-for-a-meeting) - Meeting preparation research and strategy
- [Recruitment](crews/recruitment) - Automated candidate sourcing and evaluation
- [Stock Analysis](crews/stock_analysis) - Financial analysis with SEC data integration

#### Data & Research
- [Industry Agents](crews/industry-agents) - Industry-specific agent implementations
- [Match Profile to Positions](crews/match_profile_to_positions) - CV-to-job matching with vector search
- [Meta Quest Knowledge](crews/meta_quest_knowledge) - PDF-based Q&A system
- [Markdown Validator](crews/markdown_validator) - Automated markdown validation and correction

#### Travel & Planning
- [Surprise Trip](crews/surprise_trip) - Personalized surprise travel planning
- [Trip Planner](crews/trip_planner) - Destination comparison and itinerary optimization

#### Templates
- [Starter Template](crews/starter_template) - Basic template for new CrewAI projects

### 🔌 [Integrations](/integrations)
Examples showing CrewAI integration with other platforms and services.

- [CrewAI-LangGraph](integrations/CrewAI-LangGraph) - Integration with LangGraph framework
- [Azure Model](integrations/azure_model) - Using CrewAI with Azure OpenAI
- [NVIDIA Models](integrations/nvidia_models) - Integration with NVIDIA's AI ecosystem

### 📓 [Notebooks](/Notebooks)
Jupyter notebook examples for interactive exploration and learning.

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/crewAIInc/crewAI-examples.git
   cd crewAI-examples
   ```

2. **Choose an example category**
   - For multi-crew orchestration → check `/flows`
   - For standard crews → check `/crews`
   - For platform integrations → check `/integrations`

3. **Navigate to specific example**
   ```bash
   cd crews/marketing_strategy  # or any other example
   ```

4. **Install dependencies with UV**
   ```bash
   uv sync  # Installs all dependencies and creates virtual environment
   ```

5. **Follow the example's README**
   Each example contains specific setup instructions and usage guides

## 📚 Learning Path

### Beginners
Start with:
1. [Starter Template](crews/starter_template) - Basic crew structure
2. [Instagram Post](crews/instagram_post) - Simple content creation
3. [Job Posting](crews/job-posting) - Straightforward business use case

### Intermediate
Explore:
1. [Marketing Strategy](crews/marketing_strategy) - Multi-agent collaboration
2. [Self Evaluation Loop Flow](flows/self_evaluation_loop_flow) - Iterative workflows
3. [Stock Analysis](crews/stock_analysis) - External API integration

### Advanced
Deep dive into:
1. [Content Creator Flow](flows/content_creator_flow) - Multi-crew orchestration with dynamic routing
2. [Write a Book with Flows](flows/write_a_book_with_flows) - Complex parallel execution
3. [Lead Score Flow](flows/lead-score-flow) - Human-in-the-loop patterns
4. [CrewAI-LangGraph](integrations/CrewAI-LangGraph) - Framework integration

## 🛠 Common Patterns

- **Configuration**: Most examples use YAML files for agent/task definitions
- **Tools**: Examples showcase integration with APIs, databases, and file systems
- **Flows**: Advanced examples demonstrate state management and orchestration
- **Training**: Several examples include agent training capabilities

## 📝 Contributing

We welcome contributions! Please feel free to submit examples showcasing new use cases or improvements to existing ones.

## 📄 License

This repository is maintained by the CrewAI team. Check individual examples for specific licensing information.

---

## 🔗 Related Resources

- **[CrewAI Framework](https://github.com/crewAIInc/crewAI)** - Main CrewAI repository
- **[CrewAI Cookbooks](https://github.com/crewAIInc/crewAI-cookbook)** - Feature-focused tutorials and guides
- **[CrewAI Documentation](https://docs.crewai.com)** - Comprehensive documentation
- **[CrewAI Community](https://community.crewai.com)** - Join our community discussions

---

Maintainer: [Md Ejaj Mahmud](https://github.com/ejajmahmud).