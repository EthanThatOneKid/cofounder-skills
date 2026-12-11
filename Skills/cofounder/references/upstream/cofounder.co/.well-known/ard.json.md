# Agentic Resource Discovery catalog

Source: https://cofounder.co/.well-known/ard.json
Fetched from: https://cofounder.co/.well-known/ard.json

{
  "entries": [
    {
      "identifier": "urn:air:cofounder.co:mcp:cofounder",
      "displayName": "Cofounder MCP Server",
      "type": "application/mcp-server-card+json",
      "url": "https://api.cofounder.co/mcp/server-card",
      "description": "Hosted Streamable HTTP MCP server giving agents shared company context and tools for hosting, databases, domains, email, CRM, ads, payments, and research.",
      "representativeQueries": [
        "run a company with an AI agent",
        "provision hosting, domain, email, and CRM for a startup",
        "manage company tasks, roadmap, and customer outreach via MCP"
      ]
    },
    {
      "identifier": "urn:air:cofounder.co:skills:index",
      "displayName": "Cofounder Agent Skills",
      "type": "application/agent-skills+json",
      "url": "https://cofounder.co/.well-known/agent-skills/index.json",
      "description": "Index of Cofounder onboarding and operational skills for CLI and MCP agents.",
      "representativeQueries": [
        "install Cofounder skills for an AI coding agent",
        "set up a company with Cofounder CLI or MCP"
      ]
    },
    {
      "identifier": "urn:air:cofounder.co:skills:cli-onboarding",
      "displayName": "Cofounder CLI Onboarding Skill",
      "type": "application/agent-skills+md",
      "url": "https://app.cofounder.co/cli-onboarding/skill.md",
      "description": "Step-by-step skill to install the Cofounder CLI, authenticate, create a company, and verify managed resources.",
      "representativeQueries": [
        "install the cofounder CLI and authenticate",
        "create and set up a company using the cofounder CLI"
      ]
    },
    {
      "identifier": "urn:air:cofounder.co:skills:mcp-onboarding",
      "displayName": "Cofounder MCP Onboarding Skill",
      "type": "application/agent-skills+md",
      "url": "https://app.cofounder.co/mcp-onboarding/skill.md",
      "description": "Step-by-step skill to connect an agent to the Cofounder MCP server, sign in, and set up a company.",
      "representativeQueries": [
        "connect Claude or Codex to the Cofounder MCP server",
        "onboard a new company through Cofounder MCP"
      ]
    }
  ]
}
