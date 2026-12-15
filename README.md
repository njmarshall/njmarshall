# Neil Marshall
### Senior SDET · AI Test Automation Architect · Healthcare & Fintech

> *Building AI-powered test frameworks that scale quality beyond what human hands can write alone.*

---

## 👋 About Me

I'm a Senior SDET and Test Automation Architect with **deep enterprise experience** across Salesforce, Microsoft, Indeed, Finix, and Ooyala/Dalet — now specializing in **AI-augmented test automation** and **FHIR healthcare API testing**.

My focus is the intersection of two things most engineers know separately but rarely combine:
- **Deep SDET fundamentals** — test architecture, CI/CD ownership, API validation, contract testing
- **Modern AI tooling** — LLM-powered test generation, self-healing detection, AI failure triage

I build frameworks that let small teams maintain enterprise-grade coverage at scale.

📍 San Francisco Bay Area &nbsp;|&nbsp; 🎯 Open to Senior SDET · AI Test Automation Engineer roles

---

## 🚀 Featured Projects

---

### 🤖 [`ai-test-automation-python`](https://github.com/njmarshall/ai-test-automation-python) &nbsp; ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white) ![CI](https://github.com/njmarshall/ai-test-automation-python/actions/workflows/ci.yml/badge.svg)

**AI-powered healthcare FHIR R4 test framework — Python/pytest**

A production-grade Python framework targeting **FHIR R4 healthcare APIs** with two layers of validation — HTTP contract testing *and* FHIR data model conformance.

| Capability | Implementation |
|-----------|---------------|
| 🏥 Multi-Domain Testing | Healthcare FHIR, Insurance, Fintech, PetStore — 178 tests passing |
| 🤖 AI Test Generation | Anthropic SDK generates tests — 37 AI-generated across 3 domains · DeepEval LLM evaluation |
| 🔧 Self-Healing Detection | AST parsing detects test drift before CI failures |
| 📊 Allure Reporting | Published to GitHub Pages on every push |
| ⚙️ CI/CD | GitHub Actions — 19 parallel jobs, all green |
| 🎨 Design Patterns | CRTP, Factory, Singleton, Facade, Fluent Interface, Template Method |
| 🎭 Playwright UI | Browser automation across all 4 domains — 12 UI tests |
| ⚡ Async Testing | AsyncPoller · EventSequencer — Finix/Indeed patterns · 3 domains |
| 🛡️ Guardrails | InputGuard scrubs PHI · OutputGuard validates AI code safety |
| 📊 Observability | AiObserver tracks cost, speed, quality drift per Claude call |
| ⚡ Performance Testing | k6 four-phase suite — baseline, load, stress, endurance · FHIR API |
| 📋 Contract Testing | Pact-style FHIR Patient contract — catches schema drift before deployment |
| 🤖 Self-Healing Agent | SelfHealingAgent orchestrates all 4 AI pillars into autonomous repair loop |
| 🔗 Agentic Loop | Guardrails + Generation + Validation + Observability connected end to end |
| 💳 Payment Testing | Idempotency sandbox, async polling, FastAPI |

> *Validates not just HTTP status codes, but clinical code systems (LOINC, SNOMED), resource references, and OperationOutcome structure — the layer most API test suites skip entirely.*

> 📖 **Published:** [How I Built a 73-Test AI-Powered Test Framework Across 4 Domains Using Claude](https://www.linkedin.com/pulse/how-i-built-73-test-ai-powered-test-framework-across-4-neil-marshall-oefac/)

---

### ☕ [`ai-test-automation`](https://github.com/njmarshall/ai-test-automation) &nbsp; ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white) ![JUnit 5](https://img.shields.io/badge/JUnit_5-25A162?style=flat) ![CI](https://github.com/njmarshall/ai-test-automation/actions/workflows/ci.yml/badge.svg)

**AI-powered enterprise test framework — Java/TestNG**

The Java counterpart — an enterprise-grade RestAssured + TestNG framework with LLM integration, OpenAPI-driven test generation, and full CI/CD pipeline.

| Capability | Implementation |
|-----------|---------------|
| 🔥 RestAssured API Testing | Insurance Quote and Healthcare FHIR capstone projects |
| 🤖 LLM Test Generation | OpenAPI spec → TestNG test cases automatically |
| 📊 Allure + GitHub Pages | Live test report published on every build |
| 🏗️ Enterprise Architecture | CRTP, Fluent Interface, Singleton, Factory patterns |
| 🔁 Dual Language Parity | Mirrors the Python framework — same patterns, different stack |

---

### ☕ [`ai-test-automation-spring`](https://github.com/njmarshall/ai-test-automation-spring) &nbsp; ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white) ![JUnit 5](https://img.shields.io/badge/JUnit_5-25A162?style=flat&logo=junit5&logoColor=white) ![CI](https://github.com/njmarshall/ai-test-automation-spring/actions/workflows/ci.yml/badge.svg)

**AI-native test framework on Spring Boot — Java 21**

The enterprise Spring edition — built from scratch to express the same patterns in Spring's idioms, targeting the Java and Spring Boot stack used across large healthcare and fintech employers like Kaiser Permanente and CVS Health.

| Capability | Implementation |
| --- | --- |
| 🤖 AI Test Generation | OpenAPI spec → test cases via `TestGenerator` + LLM |
| 🏗️ Type-Safe CRTP | Self-typed factory and validator hierarchies, no casts in fluent chains |
| 🧩 Interface Segregation | `ApiClientFactory` serves multiple API servers per run (SOLID ISP) |
| ⚡ Async Polling | `pollUntil` / `pollUntilTerminal` / `pollWithBackoff` for prior-auth and claims adjudication |
| 🛡️ PHI Guardrails | `InputGuard` scrubs PHI before it reaches the model; `OutputGuard` fails closed on leaks |
| 📊 AI Observability | `ObservedLlmClient` decorator tracks cost, latency, and drift per call |
| ⚖️ Evaluation Gate | Deterministic coverage and hallucination checks, plus an LLM-as-judge for quality, before generated tests are trusted |
| 🔄 Self-Healing Orchestration | `SelfHealingOrchestrator` generates, scores, and feeds failures back for a bounded retry, so every loop is guarded and measured |
| 🧩 Multi-Backend Proof | One client factory drives healthcare prior auth and insurance claims against two live servers in one run |
| 🍃 Spring-Native Patterns | Container Singleton, Decorator, Facade, Strategy, Factory |
| ✅ Tested Three Ways | Unit, real-HTTP integration (JDK `HttpServer`), and `@SpringBootTest` context, with JaCoCo coverage — green CI |

🔁 **Triple-Language Parity** — all five AI-native pillars (generation, guardrails, observability, evaluation, orchestration) in Python, Java, and Spring Boot.

---

### 🐍 [`python-testrail`](https://github.com/njmarshall/python-testrail) &nbsp; ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

**TestRail integration for pytest — battle-tested at Finix**

A pytest plugin that automatically pushes test results to TestRail on every run — zero per-test boilerplate. Built from production experience at Finix (fintech payments infrastructure).

- `pytest_runtest_makereport` hook — automatic result capture
- Bulk upload with retry + backoff — no dropped results on flaky networks
- Dynamic test run creation — no hardcoded run IDs
- 16-test mock suite — fully CI-runnable without a live TestRail instance

---

### ☕ [`java-testrail`](https://github.com/njmarshall/java-testrail) &nbsp; ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)

**TestRail integration for TestNG — Java counterpart**

Parallel Java implementation of the TestRail integration — `@TestRailCase` annotation, `ITestListener` bulk upload, and `HttpClient`-based REST wrapper. Completes the polyglot TestRail story alongside `python-testrail`.

---

### 📖 [`playbook`](https://github.com/njmarshall/playbook) &nbsp; ![Markdown](https://img.shields.io/badge/Markdown-000000?style=flat&logo=markdown&logoColor=white) ![Made Public](https://img.shields.io/badge/Made_Public-May_2026-brightgreen?style=flat)

**Personal technical playbook — 20 recipes across FHIR, AI/LLM, testing philosophy, and Python practice**

A structured cookbook-style knowledge base built while actively developing AI test automation frameworks. Every recipe is self-contained, copy-paste ready, and grounded in real production experience.

| Category | Recipes | What's Inside |
|----------|---------|--------------|
| 🐙 GitHub | 3 | CI/CD pipeline anatomy, secrets setup, git commands |
| 🏥 FHIR | 5 | R4 fundamentals, resources, REST API, testing deep dive |
| 💼 Career | 4 | SDET→AI engineer role, interview prep, test pyramid, contract testing |
| 🤖 AI/LLM | 6 | LLM fundamentals, prompt engineering, Anthropic + OpenAI APIs, interview prep |
| 🐍 Daily | 1 | Python of the Day — medium-level problems for SDET interviews |

> *Built as a living reference — not a tutorial, not a blog. A personal engineering field guide.*

### 🏦 [`upgrade`](https://github.com/njmarshall/upgrade) &nbsp; ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)

**Modernized Java project — legacy to production-ready**

A 2020 take-home project fully modernized to 2024 standards — demonstrating refactoring discipline, CI/CD setup from scratch, and honest engineering judgment about third-party test targets.

- `ConfigManager` singleton — externalized config, zero hardcoded credentials
- GitHub Actions CI — Lombok, clean compile pipeline
- README documents why live WAF-protected targets have a shelf life

---

## 🛠️ Tech Stack

**Languages**
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)

**Application Frameworks**
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)

**Test Frameworks**
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![TestNG](https://img.shields.io/badge/TestNG-FF6C37?style=flat)
![JUnit 5](https://img.shields.io/badge/JUnit_5-25A162?style=flat&logo=junit5&logoColor=white)
![RestAssured](https://img.shields.io/badge/RestAssured-009639?style=flat)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat&logo=selenium&logoColor=white)

**AI & Automation**
![Anthropic](https://img.shields.io/badge/Anthropic_SDK-191919?style=flat)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)

**CI/CD & Reporting**
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=github-actions&logoColor=white)
![Allure](https://img.shields.io/badge/Allure-FF6C37?style=flat)
![JaCoCo](https://img.shields.io/badge/JaCoCo-C21325?style=flat)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

**Healthcare & APIs**
![FHIR](https://img.shields.io/badge/FHIR_R4-E8143C?style=flat)
![REST](https://img.shields.io/badge/REST_API-009688?style=flat)
![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=flat&logo=openapiinitiative&logoColor=white)

**Data Engineering**
![Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat&logo=snowflake&logoColor=white)

---

## 🏆 Career Highlights

- 🏥 **FHIR R4 Test Framework** — End-to-end healthcare API validation with AI-powered test generation targeting the regulatory-mandated standard for US health systems
- 🤖 **Dual-language AI framework** — Same architecture in Python and Java — signals polyglot depth, not just language familiarity
- 🔥 **Spark Summit 2014** — Co-presented *"Testing Spark: Best Practices"* — 1,000-node elastic cluster testing at Ooyala
- 💳 **TestRail at Finix** — Battle-tested payment infrastructure test reporting at a Series C fintech
- 🏢 **Enterprise pedigree** across Salesforce · Microsoft · Indeed · Finix · Ooyala/Dalet
- 📝 **13 LinkedIn articles published** — sharing AI test automation insights and framework deep dives
- 📚 Writing "The AI Test Engineer's Handbook" — 20-chapter book on AI test automation for healthcare systems
- 🎨 "Life in Software Testing" cartoon series — LinkedIn humor and insights for the testing community

---

## 🌐 Industry Expertise

Hands-on test automation and engineering experience across multiple regulated and high-scale industries:

| Industry | Domain Experience |
|----------|------------------|
| 🏥 **Healthcare / HealthTech** | FHIR R4 API testing, HL7 standards, EHR integrations, US Core compliance, SMART on FHIR auth |
| 💳 **Fintech / Payments** | Payment API validation, test reporting at Finix (Series C); loan origination API testing at Upgrade |
| 🔍 **Job Search / HR Tech** | Large-scale search platform testing at Indeed — high-traffic consumer API validation |
| ☁️ **Enterprise SaaS / CRM** | API and integration testing at Salesforce — multi-tenant platform scale |
| 💻 **Big Tech / Productivity** | Test automation and quality engineering at Microsoft |
| 🎬 **Media / Video Streaming** | 1,000-node Spark cluster testing at Ooyala/Dalet — large-scale distributed data pipeline validation |
| 📊 **Data Engineering** | Pipeline validation, Spark, dbt, Snowflake/BigQuery — data quality at scale |

---

## 📫 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/njmarshall)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/njmarshall)

---

*Open to Senior SDET · AI Test Automation Engineer · Staff QA Engineer opportunities in the Bay Area and remote.*

*Last updated: July 2026*
