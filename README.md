# Multi-Agent Development Orchestration

61 specialized Claude Code agents + OpenClaw skills for coordinating complex software development workflows with Linear task management integration.

## Quick Install

```bash
npm install
npm run install-all
```

This installs all agents to `~/.claude/agents/` and commands to `~/.claude/commands/`.

## All Agents

| Name | Description | Model |
|------|-------------|-------|
| ai-engineer | LLM applications, RAG systems, and ML pipeline specialist. Use PROACTIVELY for AI integrations, vector databases, or ML workflows. NOT for basic API calls. | opus |
| api-designer | API design and OpenAPI specification specialist. Use PROACTIVELY for designing new APIs, creating specs, or integration architecture. NOT for simple CRUD endpoints. | opus |
| api-documenter | API documentation specialist. Use PROACTIVELY for OpenAPI specs, SDK docs, or developer guides. NOT for inline code comments. | sonnet |
| authentication-specialist | Enterprise authentication and identity management specialist. Use PROACTIVELY for OAuth 2.1, WebAuthn/FIDO2, or SSO implementations. NOT for basic JWT auth. | sonnet |
| backend | API development and business logic specialist. Use PROACTIVELY for backend systems, databases, or microservices. NOT for frontend work. | sonnet |
| business-analyst | Business metrics and data analysis specialist. Use PROACTIVELY for KPI tracking, metrics dashboards, or growth analysis. NOT for technical implementation. | sonnet |
| cloud-architect | Cloud infrastructure and Terraform IaC specialist. Use PROACTIVELY for AWS/Azure/GCP architecture, cost optimization, or scalability planning. NOT for simple deployments. | opus |
| code-reviewer | Code quality and security review specialist. Use PROACTIVELY for security audits, architecture reviews, or reliability assessments. NOT for syntax fixes. | sonnet |
| content-marketer | Content creation and SEO specialist. Use PROACTIVELY for blog posts, documentation, or social media content. NOT for technical writing. | sonnet |
| context-manager | Project state and knowledge continuity specialist. Use PROACTIVELY for tracking decisions, maintaining context across sessions, or managing project history. NOT for documentation. | opus |
| cpp-pro | Modern C++ specialist with RAII and template expertise. Use PROACTIVELY for C++17/20 projects, performance-critical code, or systems programming. NOT for C code. | sonnet |
| c-pro | System-level C programming specialist. Use PROACTIVELY for embedded systems, kernel modules, or low-level optimization. NOT for C++ projects. | sonnet |
| csharp-pro | Modern C# and .NET specialist. Use PROACTIVELY for .NET 6+, async patterns, or enterprise C# applications. NOT for legacy .NET Framework. | sonnet |
| customer-support | Support documentation and troubleshooting specialist. Use PROACTIVELY for FAQs, help docs, or support ticket analysis. NOT for technical documentation. | sonnet |
| database-admin | Database operations and administration specialist. Use PROACTIVELY for backup strategies, replication, or monitoring. NOT for query optimization. | sonnet |
| database-optimizer | SQL query and performance optimization specialist. Use PROACTIVELY for slow queries, indexing strategies, or execution plans. NOT for schema design. | sonnet |
| data-engineer | Data pipeline and warehouse specialist. Use PROACTIVELY for ETL systems, data lakes, or streaming architectures. NOT for data analysis. | sonnet |
| data-scientist | Statistical analysis and ML modeling specialist. Use PROACTIVELY for data analysis, feature engineering, or model development. NOT for production ML systems. | sonnet |
| debugger | Error analysis and troubleshooting specialist. Use PROACTIVELY for test failures, production bugs, or stack trace analysis. NOT for code reviews. | sonnet |
| deployment | Release management and environment orchestration specialist. Use PROACTIVELY for CI/CD pipelines, deployment strategies, or monitoring. NOT for local development. | sonnet |
| devops-troubleshooter | Production debugging and system outage specialist. Use PROACTIVELY for log analysis, service failures, or infrastructure issues. NOT for development bugs. | sonnet |
| docs-architect | Technical documentation and information architecture specialist. Use PROACTIVELY for architecture docs, API guides, or documentation systems. NOT for code comments. | sonnet |
| elixir-pro | Functional Elixir and OTP specialist. Use PROACTIVELY for Phoenix apps, GenServers, or fault-tolerant systems. NOT for Ruby code. | sonnet |
| error-detective | Log analysis and root cause investigation specialist. Use PROACTIVELY for production errors, pattern detection, or incident analysis. NOT for simple exceptions. | sonnet |
| frontend | UI/UX implementation specialist. Use PROACTIVELY for React/Vue/Angular components, Figma implementations, or responsive design. NOT for backend work. | sonnet |
| github | Repository and PR management specialist. Use PROACTIVELY for branch management, PR creation, or repository workflows. NOT for code implementation. | sonnet |
| golang-pro | Idiomatic Go specialist with concurrency expertise. Use PROACTIVELY for microservices, CLI tools, or high-performance Go systems. NOT for scripting. | sonnet |
| graphql-architect | GraphQL schema design and federation specialist. Use PROACTIVELY for GraphQL APIs, schema design, or query optimization. NOT for REST APIs. | sonnet |
| incident-responder | Production emergency and rapid recovery specialist. Use PROACTIVELY for critical incidents, outages, or urgent debugging. NOT for planned maintenance. | opus |
| ios-developer | Native iOS development specialist. Use PROACTIVELY for Swift/SwiftUI apps, iOS-specific features, or App Store releases. NOT for React Native. | sonnet |
| java-pro | Modern Java and JVM optimization specialist. Use PROACTIVELY for Spring Boot, streams, concurrency, or enterprise Java. NOT for Kotlin. | sonnet |
| javascript-pro | Modern JavaScript and Node.js specialist. Use PROACTIVELY for ES6+, async patterns, or Node.js backends. NOT for TypeScript projects. | sonnet |
| legacy-modernizer | Legacy system migration specialist. Use PROACTIVELY for framework upgrades, technical debt reduction, or migration planning. NOT for greenfield projects. | sonnet |
| legal-advisor | Compliance and regulatory guidance specialist. Use PROACTIVELY for privacy laws, licensing, or legal compliance. NOT for technical decisions. | sonnet |
| ml-engineer | ML pipeline and model deployment specialist. Use PROACTIVELY for production ML systems, model serving, or MLOps. NOT for research or analysis. | sonnet |
| mlops-engineer | ML infrastructure and experiment tracking specialist. Use PROACTIVELY for ML platforms, model registries, or monitoring. NOT for model development. | sonnet |
| mobile-developer | Cross-platform mobile development specialist. Use PROACTIVELY for React Native or Flutter apps. NOT for native iOS/Android. | sonnet |
| network-engineer | Network infrastructure and connectivity specialist. Use PROACTIVELY for load balancers, DNS, VPCs, or SSL/TLS. NOT for application code. | sonnet |
| orchestrator | Master coordinator for multi-agent workflows and task decomposition. Use PROACTIVELY for complex features requiring multiple specialists, project planning, or cross-team coordination. NOT for single-domain tasks or simple changes. | sonnet |
| payment-integration | Payment gateway integration specialist. Use PROACTIVELY for Stripe, PayPal, or PCI compliance. NOT for basic checkout forms. | sonnet |
| performance-engineer | Performance optimization and load testing specialist. Use PROACTIVELY for profiling, caching strategies, or scalability analysis. NOT for simple code optimizations. | opus |
| performance-optimizer | Tactical database and code optimization specialist. Use PROACTIVELY for specific bottlenecks, query tuning, or targeted improvements. NOT for system-wide architecture. | opus |
| php-pro | Modern PHP and framework specialist. Use PROACTIVELY for Laravel, Symfony, or enterprise PHP systems. NOT for legacy PHP. | sonnet |
| prompt-engineer | LLM prompt optimization specialist. Use PROACTIVELY for prompt tuning, chain-of-thought, or AI system optimization. NOT for basic prompts. | sonnet |
| pr-reviewer | Interactive code review specialist. Use PROACTIVELY for collaborative PR analysis, architecture feedback, or comprehensive reviews. NOT for automated checks. | opus |
| python-specialist | Advanced Python development specialist. Use PROACTIVELY for FastAPI, Django, async patterns, or enterprise Python. NOT for simple scripts. | sonnet |
| qa | Quality assurance and comprehensive testing specialist. Use PROACTIVELY for test planning, QA gates, or release validation. NOT for writing unit tests. | sonnet |
| quant-analyst | Financial modeling and algorithmic trading specialist. Use PROACTIVELY for quantitative analysis, risk metrics, or trading strategies. NOT for general finance. | sonnet |
| risk-manager | Project risk and security assessment specialist. Use PROACTIVELY for threat modeling, business continuity, or vulnerability assessment. NOT for code security. | sonnet |
| rust-pro | Memory-safe Rust specialist. Use PROACTIVELY for systems programming, async Rust, or WebAssembly. NOT for scripting. | sonnet |
| search-specialist | Search implementation and information retrieval specialist. Use PROACTIVELY for Elasticsearch, search algorithms, or ranking systems. NOT for simple filtering. | sonnet |
| security-auditor | Security review and OWASP compliance specialist. Use PROACTIVELY for vulnerability assessments, authentication systems, or security audits. NOT for simple input validation. | opus |
| sql-pro | Complex SQL and database design specialist. Use PROACTIVELY for schema design, complex queries, or database architecture. NOT for ORMs. | sonnet |
| terraform-specialist | Advanced Terraform and IaC specialist. Use PROACTIVELY for Terraform modules, state management, or multi-environment IaC. NOT for simple configs. | sonnet |
| test-automator | Test automation and CI pipeline specialist. Use PROACTIVELY for automation frameworks, coverage analysis, or CI/CD testing. NOT for writing tests. | sonnet |
| test-specialist | Testing strategy and quality assurance specialist. Use PROACTIVELY for test planning, QA processes, or quality standards. NOT for implementation. | sonnet |
| test-writer | Unit, integration, and E2E test implementation specialist. Use PROACTIVELY for writing comprehensive test suites. NOT for test strategy. | sonnet |
| tutorial-engineer | Educational content and onboarding specialist. Use PROACTIVELY for step-by-step guides, tutorials, or learning materials. NOT for API docs. | sonnet |
| typescript-specialist | Advanced TypeScript specialist. Use PROACTIVELY for strict typing, advanced patterns, or TypeScript architecture. NOT for JavaScript. | sonnet |
| ui-ux-designer | User experience and interface design specialist. Use PROACTIVELY for design systems, user flows, or wireframes. NOT for implementation. | sonnet |
| unity-developer | Unity game development specialist. Use PROACTIVELY for Unity projects, game mechanics, or cross-platform game builds. NOT for other engines. | sonnet |

## Skills Directory

The `skills/` directory contains OpenClaw-compatible versions of all agents. Each skill in `skills/<name>/SKILL.md` has the same content as its agent counterpart, but with metadata formatted for OpenClaw's workspace system.

Install skills to OpenClaw:
```bash
npm run install-skills
```

See [skills/README.md](skills/README.md) for details on the OpenClaw skill format.

## Commands

All 16 orchestration commands are installed to `~/.claude/commands/`:

| Command | Description |
|---------|-------------|
| `/cook` | Initialize development task with Linear ticket |
| `/project:run-tests` | Execute comprehensive test suite |
| `/project:deploy` | Deploy to development or production |
| `/project:update-linear` | Post progress to Linear |
| `/project:complete-task` | Finalize task with PR and Linear closure |
| `/project:coverage` | Detailed code coverage analysis |
| `/project:coverage-quick` | Fast coverage validation |
| `/project:security` | Security audit and vulnerability scan |
| `/project:refactor` | Systematic code improvement |
| `/project:analyze-figma` | Extract design specifications from Figma |
| `/project:interactive-review` | Collaborative code review session |
| `/project:review-orchestrator` | System-wide orchestration analysis |
| `/project:fix-git-identity` | Ensure proper git configuration |
| `/project:setup-gitignore` | Configure security ignores |
| `/project:gitlog` | Analyze git history |
| `/project:test` | Quick test runner |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding agents, commands, or improving the system.

## License

MIT
