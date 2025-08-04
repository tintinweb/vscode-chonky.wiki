# 📋 Tool Categories & Organization

Chonky provides 60+ specialized tools organized into clear categories for efficient discovery and usage. This guide helps you understand the tool ecosystem and find the right tools for your needs.

## 🗺️ Tool Organization Overview

```
Chonky Tools (60+ total)
├── 🔒 Security Analysis (15 tools)
├── 🏗️ Contract Structure (8 tools)  
├── 📊 Code Quality & Analysis (12 tools)
├── 🌐 External Services & Research (8 tools)
├── 🛠️ Utilities & Development (10 tools)
├── 📏 Project Scoping (5 tools)
└── 🎮 Interactive Tools (4 tools)
```

## 🔒 Security Analysis Tools

**Core vulnerability detection and security pattern analysis**

### 🔹 Base 
| Tool | Description | Key Features |
|------|-------------|--------------|
| `chonky-solidity-access-control` | Access control pattern analysis | Permission systems, role-based access, modifier analysis |
| `chonky-solidity-external-calls` | External call security analysis | Call safety, return value handling, gas limits |
| `chonky-solidity-erc-compliance` | ERC standard compliance checking | ERC-20/721/1155 compliance, interface verification |
| `chonky-semgrep` | Advanced static analysis | Custom rules, pattern matching, security vulnerabilities |

### 🔸 Early Access 
| Tool | Description | Key Features |
|------|-------------|--------------|
| `chonky-solidity-reentrancy` | Reentrancy vulnerability detection | CEI pattern analysis, state change tracking |
| `chonky-solidity-oracle-dependency` | Oracle manipulation risk analysis | Price feed security, oracle failure handling |
| `chonky-function-similarity-detector` | AI-powered function pattern matching | Differential security analysis, inconsistency detection |
| `chonky-inconsistency-reporter` | Security pattern discrepancy analysis | Mixed error handling, access control variations |
| `chonky-differential-analysis-orchestrator` | Comprehensive security pattern comparison | Function categorization, consistency verification |

### ⚡ Professional 
| Tool | Description | Key Features |
|------|-------------|--------------|
| `chonky-vulnerability-database-search` | Solodit vulnerability database access | Real vulnerability research, exploit patterns |
| `chonky-diligence-vulnerability-database-search` | ConsenSys Diligence research database | Enhanced vulnerability intelligence, AI analysis |

## 🏗️ Contract Structure Tools

**Architecture analysis and contract relationship mapping**

### 🔹 Base
| Tool | Description | Key Features |
|------|-------------|--------------|
| `chonky-solidity-contract-structure` | Complete contract breakdown | State variables, functions, events, modifiers |
| `chonky-solidity-deployable-contracts` | Find deployable contracts | Dependency analysis, deployment readiness |
| `chonky-solidity-inheritance` | Inheritance tree analysis | Parent-child relationships, diamond patterns |
| `chonky-solidity-imports` | Import dependency analysis | Local/external imports, unused import detection |
| `chonky-solidity-flatten` | Contract flattening for deployment | Resolve imports, single-file output |
| `chonky-solidity-storage-layout` | Storage optimization analysis | Packing efficiency, proxy compatibility |

### 🔸 Early Access 
| Tool | Description | Key Features |
|------|-------------|--------------|
| `chonky-solidity-contract-call-graph` | Contract interaction flow analysis | External calls, internal calls, dependency graphs |
| `chonky-solidity-function-path-tracer` | Execution path analysis | Wildcard selectors, security risk assessment |

## 📊 Code Quality & Analysis Tools

**Code quality, compliance, and best practices verification**

### 🔹 Base
| Tool | Description | Key Features |
|------|-------------|--------------|
| `chonky-solhint-analyze` | Code quality analysis | Multiple file analysis, custom rules |
| `chonky-solhint-file` | Single file quality check | Individual contract analysis |
| `chonky-solhint-code` | Code snippet analysis | Quick quality checks |
| `chonky-surya-inheritance` | Inheritance visualization | Tree generation, relationship mapping |
| `chonky-surya-graph` | Control flow visualization | Function flow, complexity analysis |
| `chonky-surya-call-graph` | Function call visualization | Call relationships, dependency tracking |

### 🔸 Early Access Tier
| Tool | Description | Key Features |
|------|-------------|--------------|
| `chonky-solidity-event-analysis` | Event emission pattern analysis | Event coverage, best practices |
| `chonky-solidity-function-analysis` | Function behavior analysis | State changes, visibility patterns |
| `chonky-solidity-invariant` | Contract invariant verification | Mathematical relationships, formal properties |

### Additional Tools
| Tool | Description | Tier |
|------|-------------|------|
| `chonky-surya-graph-simple` | Simplified control flow graphs | Base |
| `chonky-surya-ftree` | Function tree analysis | Base |
| `chonky-surya-dependencies` | File dependency analysis | Base |
| `chonky-surya-parse` | AST parsing and analysis | Base |
| `chonky-surya-mdreport` | Comprehensive markdown reports | Base |

## 🌐 External Services & Research Tools

**Integration with external APIs and research databases**

### ⚡ Professional 
| Tool | Description | Key Features |
|------|-------------|--------------|
| `chonky-etherscan-info` | Etherscan API integration | Contract verification, source code retrieval |
| `chonky-sourcify-info` | Sourcify decentralized verification | Cross-chain verification, metadata analysis |
| `chonky-search_public_codebases` | GitHub code pattern search | Similar implementations, pattern research |
| `chonky-metamask-snap-analysis` | MetaMask Snap security analysis | Manifest analysis, permission review |

### Early Access/Professional
| Tool | Description | Tier |
|------|-------------|------|
| `chonky-primer-workflow-discovery` | Security resource discovery | 👑 Professional |
| `chonky-primer-loader` | Security primer loading | 👑 Professional |
| `chonky-workflow-loader` | Analysis workflow templates | 👑 Professional |
| `chonky-tool-loader` | Security tool configurations | 👑 Professional |

## 🛠️ Utilities & Development Tools

**General-purpose utilities and development assistance**

### 🔹 Base 
| Tool | Description | Key Features |
|------|-------------|--------------|
| `chonky-json-reader` | Advanced JSON processing | jq-like queries, filtering, transformation |
| `chonky-batch-json-reader` | Batch JSON processing | Multiple file analysis, aggregation |
| `chonky-datetime-utility` | Date/time operations | Timestamp generation, timezone handling |
| `chonky-memory-store` | In-memory data persistence | Key-value storage, audit data management |
| `chonky-availableTools` | Tool discovery system | Access level checking, capability exploration |
| `chonky-workspace-find_files` | File discovery utilities | Pattern matching, workspace exploration |
| `chonky-editor-decorator` | AI-powered code decoration | Visual annotations, interactive highlighting |
| `chonky-editor-diagnostics` | VS Code diagnostics management | Custom diagnostics, validation |

### 🔸 Early Access
| Tool | Description | Key Features |
|------|-------------|--------------|
| `chonky-solidity-repl` | Interactive Solidity REPL | Chisel integration, code testing |

## 📏 Project Scoping Tools

**Project analysis, metrics, and effort estimation**

### 🔹 Base
| Tool | Description | Key Features |
|------|-------------|--------------|
| `chonky-solidity-metrics-analyze_solidity_files_get_overview` | Comprehensive project metrics | SLOC, complexity, architecture analysis |
| `chonky-solidity-metrics-get_contract_call_graph` | Project call graph visualization | Contract interactions, system architecture |
| `chonky-solidity-metrics-get_contract_inheritance_graph` | Project inheritance visualization | Inheritance relationships, complexity mapping |

### ⚡ Professional 
| Tool | Description | Key Features |
|------|-------------|--------------|
| `chonky-golang-scoping` | Go project analysis | SLOC metrics, security surface mapping |
| `chonky-rust-scoping` | Rust project analysis | Unsafe code analysis, FFI boundaries |

## 🎮 Interactive Tools

**Real-time interaction and testing capabilities**

### 🔸 Early Access
| Tool | Description | Key Features |
|------|-------------|--------------|
| `chonky-solidity-repl` | Interactive Solidity execution | Real-time testing, contract deployment |

### 🔹 Base
| Tool | Description | Key Features |
|------|-------------|--------------|
| `chonky-editor-decorator` | Interactive code decoration | AI-powered annotations, visual feedback |
| `chonky-editor-diagnostics` | Real-time diagnostic feedback | Custom diagnostics, code validation |

## 🔍 Tool Selection Guide

### By Use Case

#### **Security Auditing**
1. `chonky-solidity-access-control` - Access patterns
2. `chonky-solidity-external-calls` - External call safety  
3. `chonky-solidity-reentrancy` ⚡ - Reentrancy detection
4. `chonky-differential-analysis-orchestrator` ⚡ - Comprehensive analysis
5. `chonky-vulnerability-database-search` 👑 - Research integration

#### **Code Quality Review**
1. `chonky-solhint-analyze` - Quality analysis
2. `chonky-solidity-event-analysis` ⚡ - Event patterns
3. `chonky-solidity-erc-compliance` - Standard compliance
4. `chonky-semgrep` - Pattern detection

#### **Project Scoping**
1. `chonky-solidity-metrics-analyze_solidity_files_get_overview` - Metrics
2. `chonky-solidity-deployable-contracts` - Architecture
3. `chonky-golang-scoping` 👑 / `chonky-rust-scoping` 👑 - Multi-language

#### **Architecture Analysis**
1. `chonky-solidity-contract-structure` - Structure breakdown
2. `chonky-solidity-inheritance` - Inheritance analysis
3. `chonky-surya-graph` - Visualization
4. `chonky-solidity-contract-call-graph` ⚡ - Interactions

## 🚀 Access Tiers Summary

| Tier | Tools | Monthly Cost | Key Features |
|------|-------|--------------|--------------|
| **🔹 Base** | 20+ tools | Free | Core analysis, structure, quality, utilities |
| **🔸 Early Access** | +12 tools | $5-25/month | Advanced security, function analysis, REPL |
| **⚡ Professional** | +12 tools | Contact | External APIs, databases, multi-language |

## 📊 Tool Usage Statistics

### Most Popular Tools
1. `chonky-solidity-contract-structure` - Essential for all analysis
2. `chonky-solidity-access-control` - Critical security analysis
3. `chonky-semgrep` - Versatile pattern detection
4. `chonky-solidity-external-calls` - Common vulnerability source
5. `chonky-solidity-metrics-analyze_solidity_files_get_overview` - Project understanding

### Advanced User Favorites
1. `chonky-differential-analysis-orchestrator` ⚡ - Comprehensive analysis
2. `chonky-solidity-function-path-tracer` ⚡ - Execution flow analysis
3. `chonky-vulnerability-database-search` 👑 - Research integration
4. `chonky-solidity-repl` ⚡ - Interactive testing

## 🎯 Next Steps

**Explore Specific Tiers:**
- [Base Tier Tools](Base-Tier-Tools.md) - Free tools for everyone
- [Early Access Tools](Early-Access-Tools.md) - Sponsor exclusive features
- [Professional Tools](Professional-Tools.md) - Advanced capabilities

**Learn Workflows:**
- [Security Auditing Guide](Security-Auditing-Guide.md) - Complete audit workflows
- [Project Scoping Guide](Project-Scoping-Guide.md) - Project analysis workflows

**Discover Tools:**
```typescript
// In VS Code chat
Agent: Show me chonky's tools for [category/use case]
Agent: What tools are available for my tier?
```

---

*This organization helps you quickly find the right tools for your specific analysis needs. Each tool is designed to work standalone while also integrating seamlessly with others for comprehensive analysis workflows.*
