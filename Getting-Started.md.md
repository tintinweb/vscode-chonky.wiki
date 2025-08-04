# 📚 Getting Started with Chonky

Welcome to Chonky! This guide will help you get up and running with AI-powered smart contract security analysis in minutes.

## 🔧 Installation

### Method 1: VS Code Marketplace (Recommended)
1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X / Cmd+Shift+X)
3. Search for "Chonky"
4. Click **Install**

### Method 2: Manual Installation
1. Download the latest `.vsix` file from [releases](https://github.com/tintinweb/vscode-chonky/releases)
2. Open VS Code
3. Run `Extensions: Install from VSIX...` (Ctrl+Shift+P / Cmd+Shift+P)
4. Select the downloaded file

## ✅ Prerequisites

### Required
- **VS Code**: Version 1.80 or higher
- **GitHub Copilot**: Active subscription for chat features

### Optional (for enhanced features)
- **Foundry**: For Solidity REPL functionality
- **GitHub Sponsorship**: For early access and professional features

## 🚀 First Steps

### 1. Verify Installation
After installation, you should see:
- Chonky extension in your extensions list
- `@chonky` available in chat participants

### 2. Open a Smart Contract Project
```bash
# Example: Clone a sample project
git clone https://github.com/OpenZeppelin/openzeppelin-contracts.git
cd openzeppelin-contracts
code .
```

### 3. Start Your First Chat
Open any chat window in VS Code and try:

```typescript
@chonky Hello! What can you help me with?
```

## 💬 Basic Chat Commands

Open Copilot Chat → Switch to `Agent` Mode → Ask Questions:

```typescript
// Show available tools
Agent: Show available tools

// Scope a project
Agent: Scope this project

// Basic Vulnerability Analysis
Agent: Look for vulnerabilities
```

## 🎯 Your First Security Analysis

TBD

## 🔍 Tool Discovery

### Check Available Tools
```typescript
Agent: Show me all available tools
```

### Find Tools by Category
```typescript
Agent: What security analysis tools do you have?
Agent: Show me tools for project scoping
Agent: What visualization tools are available?
```

## ⚡ Unlock More Features

### 🆓 Base Tier (Free)
You already have access to 20+ powerful tools including:
- Contract structure analysis
- Access control detection
- External calls analysis
- ERC compliance checking
- Project scoping and metrics

### ⚡ Early Access Tier
[Become a GitHub Sponsor](https://github.com/sponsors/tintinweb) to unlock:
- Advanced security analysis (reentrancy, oracle risks)
- Function tracing and path analysis
- Differential analysis tools
- Interactive Solidity REPL

### 👑 Professional Tier
For advanced users and teams:
- External API integrations (Etherscan, Sourcify)
- Vulnerability database access
- Multi-language analysis (Go, Rust)
- MetaMask Snap security analysis

## 🎨 Chat Modes

TBD

## 🛠️ Configuration

### Default Settings
Chonky works out of the box with sensible defaults. No configuration required!

### Customization
Access settings via:
1. `Ctrl+Shift+P` / `Cmd+Shift+P`
2. Search for "Chonky Settings"
3. Adjust preferences as needed

## 🚨 Troubleshooting

### Common Issues

#### Chonky not appearing in chat
- Ensure VS Code is version 1.80+
- Restart VS Code after installation
- Check that GitHub Copilot is active

#### Tools not working
- Verify file is a supported format (.sol, .go, .rs)
- Check internet connection for external tools
- See [Troubleshooting Guide](Troubleshooting.md) for detailed help

#### Sponsorship not recognized
- Sign in to GitHub in VS Code
- Wait a few minutes for cache refresh
- Use StatusBar Item or Chonky commands to check my sponsorship status

## 🎯 Next Steps

### Learn More
- [Chat Guide](Chat-Guide.md) - Master the @chonky chat participant
- [Security Auditing Guide](Security-Auditing-Guide.md) - Complete audit workflows
- [Tool Categories](Tool-Categories.md) - Explore all available tools

### Join the Community
- [GitHub Discussions](https://github.com/tintinweb/vscode-chonky/discussions) - Ask questions and share tips
- [GitHub Issues](https://github.com/tintinweb/vscode-chonky/issues) - Report bugs or request features
- [GitHub Sponsors](https://github.com/sponsors/tintinweb) - Support development

### Example Projects
Try Chonky on these sample projects:
- **OpenZeppelin Contracts**: Standard implementations
- **Uniswap V3**: Complex DeFi protocols  
- **Compound Protocol**: Lending/borrowing systems

---

**🎉 You're ready to start using Chonky!**

**Next:** [Chat Guide](Chat-Guide.md) to master the @chonky participant

**Questions?** See [FAQ](FAQ.md) or [get support](Support.md)

**Want more features?** [Become a sponsor](https://github.com/sponsors/tintinweb) for early access
