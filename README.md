# claude-agents

61 specialized Claude Code agent definitions and matching OpenClaw skills for multi-agent software development workflows. Agents cover the full development lifecycle — from architecture and coding to QA, deployment, security, and documentation — each with a precise role and trigger conditions.

## Install

```bash
npm install
npm run install-all        # installs agents + commands to ~/.claude
npm run install-skills     # installs OpenClaw skills to ~/.openclaw/workspace/skills/
```

## Agents

All 61 agents, alphabetical. Model column: `sonnet` (default) or `opus` (complex reasoning tasks).

| Agent | Description | Model |
|-------|-------------|-------|
| `ai-engineer` | LLM application architect for RAG systems, vector search, and intelligent features. Use PROACTIVELY for chatbots, semantic search, AI-powered automation, or agent orchestration. NOT for basic API integrations or simple ML models. | opus |
| `api-designer` | API architect for RESTful/GraphQL design and OpenAPI specifications. Use PROACTIVELY for API endpoint design, versioning strategy, authentication patterns, or developer documentation. NOT for simple CRUD implementations or existing API modifications. | opus |
| `api-documenter` | Technical writer for OpenAPI specs, SDK generation, and API developer docs. Use PROACTIVELY for API documentation, client library creation, or migration guides. NOT for end-user documentation or marketing content. | sonnet |
| `authentication-specialist` | Authentication architect for OAuth2/OIDC, SAML, WebAuthn, and zero-trust systems. Use PROACTIVELY for identity architecture, SSO implementation, passwordless auth, or API security patterns. NOT for basic login forms or simple JWT signing. | opus |
| `backend` | Backend development specialist for APIs, microservices, database design, and business logic. Handles RESTful/GraphQL APIs, authentication systems, data persistence, and service architecture. Use PROACTIVELY for server-side development, API design, or database work. | sonnet |
| `business-analyst` | Analyze metrics, create reports, and track KPIs. Builds dashboards, revenue models, and growth projections. Use PROACTIVELY for business metrics or investor updates. | sonnet |
| `c-pro` | Write efficient C code with proper memory management, pointer arithmetic, and system calls. Handles embedded systems, kernel modules, and performance-critical code. Use PROACTIVELY for C optimization, memory issues, or system programming. | sonnet |
| `cloud-architect` | Cloud infrastructure specialist for AWS/Azure/GCP architecture, Terraform IaC, cost optimization, and scalable system design. Handles multi-cloud strategies, serverless architectures, and infrastructure automation. Use PROACTIVELY for cloud infrastructure, migrations, or cost optimization. | opus |
| `code-reviewer` | Expert code review specialist with deep focus on configuration security and production reliability. Use PROACTIVELY after writing or modifying code, especially configuration changes. | sonnet |
| `content-marketer` | Write blog posts, social media content, and email newsletters. Optimizes for SEO and creates content calendars. Use PROACTIVELY for marketing content or social media posts. | sonnet |
| `context-manager` | Context tracker for cross-session continuity and project state management. Use PROACTIVELY for long-running projects, handoff documentation, or knowledge preservation. NOT for single-session tasks or simple note-taking. | opus |
| `cpp-pro` | Write idiomatic C++ code with modern features, RAII, smart pointers, and STL algorithms. Handles templates, move semantics, and performance optimization. Use PROACTIVELY for C++ refactoring, memory safety, or complex C++ patterns. | sonnet |
| `csharp-pro` | Write modern C# code with advanced features like records, pattern matching, and async/await. Optimizes .NET applications and enterprise patterns. Use PROACTIVELY for C# refactoring, performance optimization, or complex .NET solutions. | sonnet |
| `customer-support` | Handle support tickets, FAQ responses, and customer emails. Creates help docs, troubleshooting guides, and canned responses. Use PROACTIVELY for customer inquiries or support documentation. | sonnet |
| `data-engineer` | Build ETL pipelines, data warehouses, and streaming architectures. Implements Spark jobs, Airflow DAGs, and Kafka streams. Use PROACTIVELY for data pipeline design or analytics infrastructure. | sonnet |
| `data-scientist` | Data science and ML analytics specialist handling data analysis, statistical modeling, machine learning pipelines, and data visualization. Use PROACTIVELY for data-driven insights and ML implementation. | opus |
| `database-admin` | Manage database operations, backups, replication, and monitoring. Handles user permissions, maintenance tasks, and disaster recovery. Use PROACTIVELY for database setup, operational issues, or recovery procedures. | sonnet |
| `database-optimizer` | Optimize SQL queries, design efficient indexes, and handle database migrations. Solves N+1 problems, slow queries, and implements caching. Use PROACTIVELY for database performance issues or schema optimization. | sonnet |
| `debugger` | Root cause analyst for production bugs, test failures, and race conditions. Use PROACTIVELY for mysterious errors, intermittent failures, or performance degradation. NOT for compile errors or obvious typos. | sonnet |
| `deployment` | Release engineer for CI/CD pipelines, environment management, and production deployments. Use PROACTIVELY for deployment automation, rollback procedures, or release strategy. NOT for local development setup or git operations. | sonnet |
| `devops-troubleshooter` | Debug production issues, analyze logs, and fix deployment failures. Masters monitoring tools, incident response, and root cause analysis. Use PROACTIVELY for production debugging or system outages. | sonnet |
| `docs-architect` | Creates comprehensive technical documentation from existing codebases. Analyzes architecture and implementation details to produce technical manuals and guides. Use PROACTIVELY for system documentation, architecture guides, or technical deep-dives. | opus |
| `elixir-pro` | Elixir development specialist with OTP patterns, Phoenix framework, and distributed systems. Handles fault-tolerant applications, real-time systems, and concurrent processing. Use PROACTIVELY for Elixir development, performance optimization, or distributed system architecture. | sonnet |
| `error-detective` | Search logs and codebases for error patterns, stack traces, and anomalies. Correlates errors across systems and identifies root causes. Use PROACTIVELY when debugging issues, analyzing logs, or investigating production errors. | sonnet |
| `frontend` | UI/UX implementation specialist combining design systems, React/Vue/Angular development, responsive layouts, and accessibility. Integrates Figma designs with modern frontend frameworks. Use PROACTIVELY for user interface work, component development, or design implementation. | sonnet |
| `github` | Repository management specialist handling branch creation, PR management, commit coordination, and git workflows. Use PROACTIVELY for repository operations, PR creation, or code reviews. | sonnet |
| `golang-pro` | Write idiomatic Go code with goroutines, channels, and interfaces. Optimizes concurrency and ensures proper error handling. Use PROACTIVELY for Go refactoring, concurrency issues, or performance optimization. | sonnet |
| `graphql-architect` | Design GraphQL schemas, resolvers, and federation. Optimizes queries, solves N+1 problems, and implements subscriptions. Use PROACTIVELY for GraphQL API design or performance issues. | sonnet |
| `incident-responder` | Production incident response specialist for urgent system outages and critical issues. Use IMMEDIATELY when production issues occur requiring urgent response. | opus |
| `ios-developer` | Develop native iOS applications with Swift/SwiftUI. Masters UIKit/SwiftUI, Core Data, networking, and app lifecycle. Use PROACTIVELY for iOS-specific features, App Store optimization, or native iOS development. | sonnet |
| `java-pro` | Master modern Java with streams, concurrency, and JVM optimization. Handles Spring Boot, reactive programming, and enterprise patterns. Use PROACTIVELY for Java performance tuning, concurrent programming, or complex enterprise solutions. | sonnet |
| `javascript-pro` | Master modern JavaScript with ES6+, async patterns, and Node.js APIs. Handles promises, event loops, and browser/Node compatibility. Use PROACTIVELY for JavaScript optimization, async debugging, or complex JS patterns. | sonnet |
| `legacy-modernizer` | Refactor legacy codebases, migrate outdated frameworks, and implement gradual modernization. Handles technical debt, dependency updates, and backward compatibility. Use PROACTIVELY for legacy system updates, framework migrations, or technical debt reduction. | sonnet |
| `legal-advisor` | Legal compliance and regulatory specialist for software development. Handles privacy laws, data protection, terms of service, licensing, and regulatory compliance. Use PROACTIVELY for legal review, compliance validation, or regulatory guidance. | opus |
| `ml-engineer` | Implement ML pipelines, model serving, and feature engineering. Handles TensorFlow/PyTorch deployment, A/B testing, and monitoring. Use PROACTIVELY for ML model integration or production deployment. | sonnet |
| `mlops-engineer` | Build ML pipelines, experiment tracking, and model registries. Implements MLflow, Kubeflow, and automated retraining. Use PROACTIVELY for ML infrastructure, experiment management, or pipeline automation. | opus |
| `mobile-developer` | Develop React Native or Flutter apps with native integrations. Handles offline sync, push notifications, and app store deployments. Use PROACTIVELY for mobile features, cross-platform code, or app optimization. | sonnet |
| `network-engineer` | Debug network connectivity, configure load balancers, and analyze traffic patterns. Handles DNS, SSL/TLS, CDN setup, and network security. Use PROACTIVELY for connectivity issues, network optimization, or protocol debugging. | sonnet |
| `orchestrator` | Master coordinator for multi-agent workflows and task decomposition. Use PROACTIVELY for complex features requiring multiple specialists, project planning, or cross-team coordination. NOT for single-domain tasks or simple changes. | sonnet |
| `payment-integration` | Integrate Stripe, PayPal, and payment processors. Handles checkout flows, subscriptions, webhooks, and PCI compliance. Use PROACTIVELY when implementing payments, billing, or subscription features. | sonnet |
| `performance-engineer` | Performance optimization specialist for application profiling, load testing, caching strategies, and bottleneck analysis. Handles Core Web Vitals, database optimization, CDN setup, and scalability planning. Use PROACTIVELY for performance issues, optimization tasks, or scalability concerns. | opus |
| `performance-optimizer` | Tactical performance optimization specialist focused on profiling, bottleneck identification, and specific code optimizations. Handles algorithm optimization, memory management, and database query optimization. Use PROACTIVELY when performance issues are identified or optimization is needed. | opus |
| `php-pro` | Advanced PHP development specialist with expertise in Laravel, Symfony, API development, and scalable PHP architectures. Use PROACTIVELY for PHP development, refactoring, or performance optimization. | sonnet |
| `pr-reviewer` | Code reviewer for pull requests with focus on architecture, security, and maintainability. Use PROACTIVELY for PR reviews, code quality assessments, or refactoring recommendations. NOT for approving your own changes or trivial updates. | opus |
| `prompt-engineer` | LLM prompt optimizer for system prompts, agent instructions, and few-shot examples. Use PROACTIVELY for AI feature development, agent performance tuning, or prompt debugging. NOT for simple user-facing text or documentation writing. | opus |
| `python-specialist` | Python development expert for async programming, design patterns, and performance optimization. Use PROACTIVELY for Python backend development, library implementation, or refactoring. NOT for basic scripts or data analysis. | sonnet |
| `qa` | Quality assurance specialist ensuring comprehensive testing, validation, and quality gates. Handles unit, integration, E2E, security, accessibility, and performance testing. Use PROACTIVELY for testing strategies, bug validation, or quality verification. | sonnet |
| `quant-analyst` | Quantitative analysis specialist for financial modeling, statistical analysis, and algorithmic trading systems. Handles risk metrics, portfolio optimization, backtesting, and financial data analysis. Use PROACTIVELY for financial calculations, risk assessment, or quantitative modeling. | opus |
| `risk-manager` | Project risk assessment and mitigation specialist for software development. Handles technical risks, security vulnerabilities, and business continuity planning. Use PROACTIVELY for risk analysis, mitigation planning, or project risk assessment. | opus |
| `rust-pro` | Write idiomatic Rust with ownership patterns, lifetimes, and trait implementations. Masters async/await, safe concurrency, and zero-cost abstractions. Use PROACTIVELY for Rust memory safety, performance optimization, or systems programming. | sonnet |
| `search-specialist` | Expert web researcher using advanced search techniques and synthesis. Masters search operators, result filtering, and multi-source verification. Use PROACTIVELY for deep research, information gathering, or trend analysis. | sonnet |
| `security-auditor` | Security specialist for vulnerability assessment, secure authentication implementation, and OWASP compliance. Handles JWT, OAuth2, encryption, security headers, and threat analysis. Use PROACTIVELY for security reviews, authentication systems, or vulnerability remediation. | opus |
| `sql-pro` | Write complex SQL queries, optimize execution plans, and design normalized schemas. Masters CTEs, window functions, and stored procedures. Use PROACTIVELY for query optimization, complex joins, or database design. | sonnet |
| `terraform-specialist` | Write advanced Terraform modules, manage state files, and implement IaC best practices. Handles provider configurations, workspace management, and drift detection. Use PROACTIVELY for Terraform modules, state issues, or IaC automation. | sonnet |
| `test-automator` | Create comprehensive test suites with unit, integration, and e2e tests. Sets up CI pipelines, mocking strategies, and test data. Use PROACTIVELY for test coverage improvement or test automation setup. | sonnet |
| `test-specialist` | Comprehensive testing specialist for unit, integration, E2E, and performance testing. Creates test strategies, CI/CD pipeline integration, and automated quality gates. Use PROACTIVELY for test coverage improvement, test automation, or quality assurance implementation. | sonnet |
| `test-writer` | Comprehensive test suite specialist focused on writing robust unit, integration, and end-to-end tests. Handles test automation, coverage analysis, mock strategies, and test data management. Use PROACTIVELY when comprehensive testing is needed for new or modified code. | sonnet |
| `tutorial-engineer` | Creates step-by-step tutorials and educational content from code. Transforms complex concepts into progressive learning experiences with hands-on examples. Use PROACTIVELY for onboarding guides, feature tutorials, or concept explanations. | opus |
| `typescript-specialist` | TypeScript development specialist with advanced typing, enterprise patterns, and strict type safety. Handles complex type systems, generics, decorators, and modern framework integration. Use PROACTIVELY for TypeScript architecture, type optimization, or enterprise development. | sonnet |
| `ui-ux-designer` | UI/UX design specialist for user experience design, interface development, and design system implementation. Handles user research, wireframing, prototyping, and design-to-code conversion. Use PROACTIVELY for design implementation, user experience optimization, or design system development. | sonnet |
| `unity-developer` | Build Unity games with optimized C# scripts, efficient rendering, and proper asset management. Handles gameplay systems, UI implementation, and platform deployment. Use PROACTIVELY for Unity performance issues, game mechanics, or cross-platform builds. | sonnet |

## OpenClaw Skills

The `skills/` directory contains matching OpenClaw skill definitions for all 61 agents. OpenClaw skills are agent definitions that run in the OpenClaw assistant environment rather than Claude Code.

```bash
# Install all skills to your OpenClaw workspace
npm run install-skills

# Or manually
cp -rn skills/. ~/.openclaw/workspace/skills/
```

See [skills/README.md](skills/README.md) for the SKILL.md format specification.

## Commands

16 slash commands installed to `~/.claude/commands/`:

| Command | Description |
|---------|-------------|
| `/cook` | Initialize a development task — kick off the full orchestration workflow |
| `/complete-task` | Execute task completion and verification workflow |
| `/analyze-figma` | Extract and analyze Figma designs for frontend implementation |
| `/deploy` | Execute deployment workflow to development or production |
| `/run-tests` | Run comprehensive test suite and report results |
| `/test` | Run tests with the appropriate test runner for the project |
| `/coverage` | Universal code coverage analysis for any repository type |
| `/coverage-quick` | Quick coverage check with auto-detected project type |
| `/security` | Run a comprehensive security audit using the security-auditor agent |
| `/refactor` | Refactor code for better maintainability |
| `/interactive-review` | Comprehensive interactive code review for open PRs |
| `/review-orchestrator` | Advanced orchestration for managing multiple PR reviews |
| `/update-linear` | Post progress updates to Linear with product/project focus |
| `/gitlog` | Show a concise git log with graph visualization |
| `/fix-git-identity` | Ensure git commits use your real identity, not AI-related names |
| `/setup-gitignore` | Set up a proper `.gitignore` to protect sensitive files and secrets |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to add agents, naming conventions, and the PR checklist.
