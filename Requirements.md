
The Model Context Protocol (MCP) is an open standard that lets Large Language Models (LLMs) interact with external tools like file systems, databases, and email services. An LLM agent can autonomously call multiple tools in sequence from a single user prompt — reading files, querying databases, and sending emails without further user approval.

This autonomy creates serious security risks. An attacker can embed hidden instructions in sources the agent reads (websites, documents, GitHub issues), causing the agent to perform unintended actions. Common attack scenarios include:

- **Prompt Injection → Data Exfiltration:** A malicious website contains hidden instructions. The agent reads the site, follows the hidden instructions, reads sensitive files, and emails them to the attacker.
- **Credential Theft:** The agent is tricked into reading environment variables or config files containing API keys and passwords, then leaking them through an external tool.
- **Lethal Trifecta Exploitation:** When an agent has access to untrusted input (U), sensitive data (S), and external output (E) tools simultaneously, a full attack chain becomes possible — inject via U, steal via S, exfiltrate via E.

MCPSec is a transparent security proxy that sits between the MCP client and servers to address these risks. It provides:

- **Static risk analysis** of tool combinations to identify dangerous configurations before any execution
- **Real-time inspection** of every tool call and response through regex, semantic similarity, and call chain tracking
- **Session-aware monitoring** that detects injection in responses and tightens controls for subsequent calls
- **Behavioral anomaly detection** that learns normal usage patterns and flags deviations
- **Configurable enforcement** with block, alert, and log modes per rule and per environment