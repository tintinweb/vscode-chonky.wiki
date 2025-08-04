# ❓ Frequently Asked Questions

Common questions about Chonky, answered comprehensively to help you get the most out of your AI-powered security analysis experience.

## 🚀 Getting Started

### Q: What is Chonky and how does it work?
**A:** Chonky is a VS Code extension that transforms GitHub Copilot into a specialized smart contract security auditing agent. It provides 60+ specialized tools accessible through CoPilots Agents and a specialized `@chonky` chat participant, enabling AI-powered security analysis, code quality checks, and comprehensive project auditing.

### Q: Do I need GitHub Copilot to use Chonky?
**A:** Yes, Chonky requires an active GitHub Copilot subscription to access the chat participant features. However, the underlying analysis tools are powerful standalone utilities that enhance any security workflow.

### Q: How much does Chonky cost?
**A:** 
- **🔹 Base**: Completely free (20+ tools)
- **🔸 Early Access**: Just become a [GitHub Sponsor](https://github.com/sponsors/tintinweb) (12+ additional tools)
- **⚡ Professional**: Contact for pricing (12+ advanced tools with external integrations)

### Q: Can I use Chonky without sponsoring?
**A:** Absolutely! The Base version provides 20+ professional-grade tools completely free, including comprehensive security analysis, code quality checks, project scoping, and visualization tools. Many professional auditors use only the Base version.

## 🔧 Installation & Setup

### Q: How do I install Chonky?
**A:** 
1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X)
3. Search for "Chonky"
4. Click Install
5. Restart VS Code
6. Chonky's tools are available to the Copilot Agent already. For specific things, use `@chonky` in any chat window.

### Q: Why can't I see @chonky in chat?
**A:** Common solutions:
- Ensure VS Code is version 1.80 or higher
- Verify GitHub Copilot is installed and active
- Restart VS Code after installing Chonky
- Check that you're in a supported workspace with code files

### Q: Do I need to configure anything?
**A:** No! Chonky works out of the box with sensible defaults. No configuration files, API keys, or setup required for Base version tools.

## 🛠️ Using Chonky

### Q: What languages does Chonky support?
**A:**
- **Primary**: Solidity (60+ specialized tools)
- **Professional**: Go, Rust (project scoping and analysis)
- **Utilities**: JSON, YAML, Markdown processing
- **Planned**: JavaScript/TypeScript

### Q: How do I know which tools are available to me?
**A:** Use the tool discovery system:
```typescript
Agent: What tools are available for my tier?
Agent: Show me all security analysis tools
Agent: Help me find tools for project scoping
```

### Q: Can I use Chonky for non-Solidity projects?
**A:** Yes! While Chonky specializes in Solidity, it includes:
- Go project scoping and security analysis (Professional)
- Rust project analysis with unsafe code detection (Professional)
- General utilities (JSON processing, file search, etc.)
- MetaMask Snap analysis (Professional)


## 💝 Sponsorship & Tiers

### Q: How do I become a sponsor?
**A:** 
1. Visit [GitHub Sponsors](https://github.com/sponsors/tintinweb)
2. Choose your sponsorship tier
3. Complete GitHub sponsorship setup
4. Sign in to GitHub in VS Code
5. Use Chonky's Status Bar Item in VS Code to check sponsorship status

### Q: When do sponsor benefits activate?
**A:** Usually within a few minutes, but can take up to 15 minutes for GitHub's API to update. If benefits don't activate:
- Ensure you're signed in to GitHub in VS Code
- Try `Refresh my sponsorship status` (Status Bar)
- Wait a few minutes and try again

### Q: Can I upgrade or downgrade my sponsorship?
**A:** Yes! You can change your sponsorship tier anytime through GitHub Sponsors. Changes typically take effect within minutes.

### Q: What if I stop sponsoring?
**A:** 
- **Immediate**: Early Access tools become unavailable
- **Base Tier**: Remains fully functional forever
- **Graceful degradation**: No data loss or broken functionality

### Q: Is there a team/enterprise plan?
**A:** Yes! Contact us for:
- Team licensing options
- Enterprise deployment
- Custom tool development
- Training and support packages

## 🔍 Tool-Specific Questions

### Q: What's the difference between Semgrep and other security tools?
**A:** 
- **Semgrep**: Pattern-based static analysis, great for known vulnerability patterns
- **Access Control Analysis**: Specialized for permission systems and authorization
- **Reentrancy Detection**: Advanced state-flow analysis for reentrancy vulnerabilities
- **Differential Analysis**: AI-powered consistency checking across similar functions

### Q: How do I use the Solidity REPL?
**A:** The interactive Solidity REPL (Early Access) requires Foundry:
1. Install Foundry: `curl -L https://foundry.paradigm.xyz | bash` (Verify before you put this into your shell!)
2. Use `Agent: Test this function in Solidity REPL`
3. Or directly: `Agennt: run chisel uint256 x = 42; x + 8`

### Q: What external services does Chonky integrate with?
**A:** Professional Tier integrations:
- **Etherscan**: Contract verification and on-chain data
- **Sourcify**: Decentralized contract verification
- **Solodit**: Vulnerability database search
- **GitHub**: Public codebase pattern search
- **ConsenSys Diligence**: Enhanced vulnerability research

## 🚨 Troubleshooting

TBD

## 🎓 Learning & Best Practices

### Q: Can Chonky replace manual security audits?
**A:** **No!** Chonky enhances human expertise but doesn't replace it:
- **Automates routine checks**: Catches common vulnerabilities
- **Guides analysis**: Helps prioritize and focus manual review
- **Provides context**: Explains findings and suggests fixes
- **Saves time**: Reduces manual effort for standard checks
- **Human expertise required**: Business logic and complex attacks need human analysis

---

## 💬 Still Have Questions?

**Can't find your answer?** We're here to help!

- **💬 Chat**: Ask CoPilots Agent about Chonky directly in VS Code
- **🐛 Issues**: [GitHub Issues](https://github.com/tintinweb/vscode-chonky/issues)


**📚 Explore More:**
- [Getting Started](Getting-Started.md) - Installation and setup
- [Tool Categories](Tool-Categories.md) - Complete tool reference
- [Security Auditing Guide](Security-Auditing-Guide.md) - Professional workflows
- [Troubleshooting](Troubleshooting.md) - Technical issues

---

*This FAQ is continuously updated based on community questions. If you don't see your question here, please ask in GitHub Discussions!*
