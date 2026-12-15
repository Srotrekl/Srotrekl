# Hi, I'm Štěpán Rotrekl 👋

**QA Tester | almost 3 years of testing (automotive ECU) | Python · pytest · Playwright (self-study projects)**

QA Tester with a background in automotive testing, currently expanding my skills in software testing and test automation through personal projects.

Interested in API testing, UI automation, SQL and software quality.

## 🛠️ Technologies & Tools

- **Testing:** Manual Testing, API Testing, UI Testing
- **Automation:** Python, pytest, Playwright
- **API Tools:** Postman, HTTPX
- **Databases:** SQL, PostgreSQL
- **CI/CD & Reporting:** Git, GitHub Actions, Allure
- **Other:** TypeScript, Docker, Security Testing

---

## 🔍 Main Projects

These are self-study projects built with AI assistance (Claude Code).

### [Firefly-III-QA-Automation](https://github.com/Srotrekl/Firefly-III-QA-Automation)
QA automation of Firefly III, a real open-source personal finance app, run in Docker with PostgreSQL. Live dashboard: [srotrekl.github.io/Firefly-III-QA-Automation](https://srotrekl.github.io/Firefly-III-QA-Automation)

- 237 API, UI and database tests in the latest green CI run (Firefly III 6.7.14), UI tests on Chromium and Firefox
- 13 documented findings with steps and evidence, plus one security issue reported privately to the maintainer under its security policy
- CI on every push and PR builds and publishes the test dashboard

> Stack: `Playwright` · `TypeScript` · `Docker` · `PostgreSQL` · `GitHub Actions`

### [QA_automation_showcase](https://github.com/Srotrekl/QA_automation_showcase)
UI tests on SauceDemo and REST API tests on Restful Booker.

- 81 tests: 56 API and 25 UI, with Page Object Model and Pydantic response validation
- CI runs API tests on Python 3.11 to 3.13, UI tests on Chromium and Firefox, and a Postman collection
- Documented bug report for a SauceDemo demo account

> Stack: `pytest` · `Playwright` · `requests` · `Pydantic` · `Allure` · `GitHub Actions`

### [llm_qa_playground](https://github.com/Srotrekl/llm_qa_playground)
Tests of LLM behaviour against selected OWASP LLM Top 10 risks: prompt injection, jailbreak, PII leakage and hallucination.

- 111 tests, run against a local Ollama model (llama3.2:1b)
- CI runs lint, evaluator unit tests and API tests. Behaviour tests are run locally.

> Stack: `pytest` · `httpx` · `Pydantic` · `Ollama` · `Allure` · `GitHub Actions`

### [Security-test-suite](https://github.com/Srotrekl/Security-test-suite)
Security tests for OWASP Juice Shop, an intentionally vulnerable application.

- 102 tests (API and UI) mapped to OWASP Top 10 (2021) categories
- Known findings are tracked as expected failures, so CI flags changes in behaviour

> Stack: `pytest` · `httpx` · `Playwright` · `Docker` · `GitHub Actions`

### Other projects
- [QA-Learning-Hub](https://qa-learning-hub.vercel.app): interactive QA automation portfolio site
- [SQL-eshop-testing](https://github.com/Srotrekl/SQL-eshop-testing): PostgreSQL tests with pytest
- [k6-performance-showcase](https://github.com/Srotrekl/k6-performance-showcase): k6 performance test scripts
- [restful-booker-api-tests](https://github.com/Srotrekl/restful-booker-api-tests): the original API test project, now also part of QA_automation_showcase

---

## 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/stepan-rotrekl)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:steverotrekl@gmail.com)

---

*Open to QA / Test Engineer roles, Czech Republic and remote*
