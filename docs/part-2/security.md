# Security

## Prompt injection
AI reads instructions in ordinary language, so text from an email or a document can steer it. In the 2025 [EchoLeak](https://arxiv.org/html/2509.10540v1) case (CVE-2025-32711), a single email could make Microsoft 365 Copilot send internal data out with no click. The vendor closed that path.

## The Rule of Two
[Meta's guidance](https://ai.meta.com/blog/practical-ai-agent-security/): until injection can be reliably detected, an agent should have no more than two of these without human approval: untrusted input; access to private data or sensitive systems; the ability to change things or communicate externally. It supplements least privilege and does not replace it.

## Threat catalogues
[OWASP's Top 10 for LLM applications](https://genai.owasp.org/llm-top-10/) covers risks such as prompt injection, data disclosure, supply chain, poisoning, excessive agency and weaknesses in retrieval. [MITRE ATLAS](https://atlas.mitre.org/) records attack techniques against AI systems.

## What research shows
- Text can be crafted so that embedding search [retrieves it almost every time](https://arxiv.org/abs/2601.07072). Hoping an attacker's document is never retrieved is not a defence.
- A [layered defence of several agents](https://arxiv.org/abs/2509.14285v1) blocked every attack in its authors' own test set. Treat the figure as specific to that test.

## Know what you run
The [CERT-In AI Security Auditing Guidelines](https://www.cert-in.org.in/PDF/AI_Security_Auditing_Guidelines.pdf) require an AI bill of materials for production systems, listing items such as models, their sources, licences and datasets.
