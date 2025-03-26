Welcome to the cobol_bot wiki!

1. Documents and System Design
  * Proposal / Solution Overview: Overview of the solution, processing flow, and objectives of using the Bot (already discussed in previous session)
  * System Architecture Diagram: Overall architecture (Bot, LLM API, Interface, Infra...)
  * Assistant Interface Spec: Interaction method between PO/BA/SE and the Bot (web UI or chat plugin)

2. Modules
* Bot Assistant Core: Handles user requests
* COBOL Parser Module: Parses COBOL code and extracts business logic structure
* Prompt Template & LLM Handler: Prompt design and API integration with OpenAI/Gemini/...
* Document Generator Module: Converts extracted logic into technical or business documentation
* Assistant Interface (UI): Simple web interface or Slack integration depending on agreement

3. Files configuration & Operations Guide
* Configuration File Template: Template file containing Git repo link, access key, model configuration...
* Environment Setup Guide: Instructions to set up Development / Production environments
* Admin Operation Manual: Bot operation guide including restart, logging, prompt configuration, etc.
* Deployment Script / Docker: (If applicable) Scripts or containers for quick deployment of the bot and its modules