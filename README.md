# João Pedro de Faria 👋

**Software Engineering · AI Agents · ML · Observability**

I'm a Software Engineer on the AIOps team at Banco do Brasil. I build Python backend services, observability tooling, and integrations that connect AI agents with data, tools and operational systems.

I have freelance experience with companies from Canada and the UK.

I develop Model Context Protocol (MCP) servers, proxies and gateways, alongside agent orchestration and automated workflows. Most of my professional development work is maintained under a company-managed GitHub account.

## 🤖 What I'm building

At Banco do Brasil I work on AI agents for AIOps, alongside agents built by other teammates. My agents do root cause analysis on cloud incidents and open pull requests with fixes, and I'm the only engineer on the cloud side, the part visible in Grafana. They only work when observability is set up correctly, so I invest in OpenTelemetry instrumentation and MCP tooling. That's also why I contribute upstream to both projects (see below).

## 🛠️ Technical focus

- **Backend and data:** Python, FastAPI, SQL, PySpark and Pandas.
- **AI and integrations:** MCP, LangGraph, LangChain and agent workflows.
- **Observability:** OpenTelemetry and Grafana.
- **Other languages:** Go, Java and TypeScript.

## 🌱 Open source

Merged fixes and features in widely used observability and developer-tooling projects ([all merged PRs](https://github.com/pulls?q=is%3Apr+author%3Ajpdefo+is%3Amerged)):

- **OpenTelemetry**
  - [Java instrumentation #20591](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/20591): fixed Ktor server context leaking after coroutine suspension
  - [Go #9203](https://github.com/open-telemetry/opentelemetry-go/pull/9203): OTLP/HTTP exporters now decode gzip-compressed responses
  - [JS #7204](https://github.com/open-telemetry/opentelemetry-js/pull/7204): faster tracer provider registration in the API
  - [Collector releases #1719](https://github.com/open-telemetry/opentelemetry-collector-releases/pull/1719): hardened packaged systemd services
- **Grafana**
  - [Tempo #8101](https://github.com/grafana/tempo/pull/8101): fixed worker pool shutdown with concurrent jobs
  - [Grafana #134891](https://github.com/grafana/grafana/pull/134891): transformations preserve saved filters and open bounds
  - [mcp-grafana](https://github.com/grafana/mcp-grafana/pulls?q=is%3Apr+author%3Ajpdefo+is%3Amerged): alerting features (contact points, datasource-managed rules) and dashboard query fixes
- **Sentry / Yarn**
  - [sentry-javascript #25351](https://github.com/getsentry/sentry-javascript/pull/25351): restored tsx runtime instrumentation
  - [Yarn Berry #7305](https://github.com/yarnpkg/berry/pull/7305): node-modules linker keeps virtual aliases across locations

## 💼 Open to opportunities

I'm open to remote opportunities and international roles with relocation in software engineering, applied AI and data.

Contact me on [LinkedIn](https://www.linkedin.com/in/joaopedrofo/) or [jpdefo7@hotmail.com](mailto:jpdefo7@hotmail.com).
