# CareerAgent - AI Agent Buildathon

**AI-Powered Job Search Assistant with Agentic Architecture**

## What It Does

CareerAgent is an autonomous AI system that helps users:
1. **Find** perfect job matches (Matcher Agent)
2. **Generate** tailored CVs and Cover Letters (Composer Agent)
3. **Learn** from user preferences over time (Adapter Agent)

## Architecture

**Main Orchestrator + 3 Specialized Agents**

```
User Request → Webhook Trigger → Main Orchestrator Agent
    ├─→ Matcher Agent (Job Discovery)
    ├─→ Composer Agent (CV/CL Generation)
    └─→ Adapter Agent (Learning System)
```

### The Agents

**Orchestrator Agent**
- Routes user requests to specialized agents
- Coordinates multi-step workflows
- Maintains conversation context

**Matcher Agent**
- Searches for relevant job postings
- Calculates fit scores based on user profile
- Recommends best matches

**Composer Agent**
- Generates tailored CVs and cover letters
- Adapts to learned style preferences
- Validates factual accuracy

**Adapter Agent**
- Learns from user edits and feedback
- Extracts writing style preferences
- Improves future outputs

## Tech Stack

- **Workflow Engine:** n8n for agent orchestration
- **AI Model:** Google Gemini 2.5 Flash
- **Memory:** Google Sheets (user profiles, job data, style preferences)
- **Frontend:** Lovable.ai (React + TypeScript)

## Key Features

- **Autonomous agents with tools** - Not just LLM wrappers
- **Learning system** - Gets better with use
- **Cost-effective** - ~$0.01 per user session
- **Scalable** - Can handle thousands of users

## Why This Approach?

Traditional job search tools are:
- Manual and time-consuming
- Generic (one-size-fits-all CVs)
- Don't learn from user preferences

CareerAgent uses agentic AI to:
- Automate discovery and document generation
- Personalize based on your profile and edits
- Improve recommendations over time

## Demo Flow

1. **Job Discovery** - Upload profile, find matched jobs with fit scores
2. **CV Generation** - Click job card, generate tailored CV + cover letter
3. **Learning System** - Edit CV, system learns your preferences, applies to future generations

## Cost Analysis

| Agent | Tokens | Cost per Request |
|-------|--------|------------------|
| Orchestrator | 155 | $0.0002 |
| Matcher | 1,200 | $0.0015 |
| Composer | 3,500 | $0.0042 |
| Adapter | 2,100 | $0.0025 |

**Total per session:** ~$0.01 (1 cent!)

## Project Status

Built during AI Agent Buildathon. Orchestrator and Adapter agents complete. Demonstrated multi-agent architecture with tool use, memory, and learning capabilities.

## What I Learned

- Designing agentic workflows vs. single LLM calls
- Managing agent memory and context
- Tool design for autonomous agents
- Cost optimization for AI systems
- Observability for multi-agent systems

## Author

**Pierre Ortega** - Product Manager, B2B SaaS platforms  
[GitHub](https://github.com/pierreortega-pmgbg) | [LinkedIn](https://www.linkedin.com/in/pierre-ortega-98953938)

## License

MIT
