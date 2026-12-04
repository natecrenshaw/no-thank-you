# Implementations

Each way of blocking a bare "thanks" gets its own folder here, named for the platform and its reach, for example:

- `claude-code-local/`: a Claude Code hook for one user's machine
- `adk-single-agent/`: a callback for one custom ADK agent
- `litellm-global/`: a guardrail for all traffic through a LiteLLM gateway

Every folder is self-contained: its own code, tests and a `README.md` install guide. Adding a method means adding one folder.
