# Frequently Asked Questions (FAQ)

Common questions about the Automated DevOps Agent.

---

## General Questions

### Q: What does this agent do?
**A**: Automates code review using 4 AI agents (Security, Quality, Testing, Debugging) that analyze code in 30 seconds vs 2+ hours manually.

### Q: Is it free?
**A**: Yes, open-source (MIT License). You only pay for Gemini API usage (~$0.003 per review).

### Q: How accurate is it?
**A**: F1 Score of 0.74 (74%). Better than manual review (70%) and commercial tools (46-48%).

---

## Technical Questions

### Q: Which Python version?
**A**: Python 3.10 or higher.

### Q: Works offline?
**A**: No, requires internet for Gemini API.

### Q: Other languages besides Python?
**A**: Currently Python only. Java/Go/TypeScript planned.

### Q: API cost?
**A**: ~$0.003 per code review (12,500 tokens average).

---

## Security Questions

### Q: Is it safe?
**A**: **Only in isolated environments** (VMs, Docker). Never on:
- Production servers
- Systems with sensitive data
- Corporate networks (without approval)

### Q: Can it access my files?
**A**: Yes, within project directory only.

### Q: Makes network requests?
**A**: Yes, for Google Search (Stack Overflow). Can be disabled.

---

## Usage Questions

### Q: How to start?
**A**: `adk web`, open localhost:8000, type request.

### Q: What commands?
**A**: 
- "Review [file.py]"
- "Check security of [file.py]"
- "Generate tests for [file.py]"
- "Fix bugs in [file.py]"

### Q: How long?
**A**: ~30 seconds for comprehensive review.

### Q: Can I customize?
**A**: Yes! Edit `automated_devops_agent/supporting_agents.py`

---

## Performance Questions

### Q: Why inconsistent results?
**A**: AI is non-deterministic. Run multiple times for critical code.

### Q: Why did it miss a bug?
**A**: 74% F1 score = ~26% of issues might be missed. Use as tool, not replacement.

### Q: Trust autonomous fixes?
**A**: `RefactoringPipeline` auto-rolls back if tests fail. Always review fixes.

---

## Comparison Questions

### Q: vs GitHub Copilot?
**A**: Different:
- Copilot: Code completion
- This: Code review

### Q: vs SonarQube?
**A**: 
- ✅ Pros: Free, customizable, AI-powered
- ❌ Cons: Requires API, Python only (for now)

### Q: Why not ChatGPT?
**A**: Specialized:
- 4 expert agents vs 1 generalist
- Persistent memory
- Automated workflows
- Cost tracking

---

## Contributing

### Q: Can I contribute?
**A**: Yes! See [CONTRIBUTING.md](https://github.com/Devvekariya711/automated_devops_agent/blob/main/CONTRIBUTING.md)

### Q: What can I help with?
**A**: Bug fixes, new tools, multi-language support, docs, tests

### Q: Report bugs?
**A**: [GitHub Issues](https://github.com/Devvekariya711/automated_devops_agent/issues)

---

**More questions?**
- [Discussions](https://github.com/Devvekariya711/automated_devops_agent/discussions)
- Email: devvekariya711@gmail.com
