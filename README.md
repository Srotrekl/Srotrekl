# Hi, I'm Štěpán Rotrekl 👋

**QA Tester | 2.5 years automotive ECU testing | Python · pytest · Playwright (self-study projects)**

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

### [llm_qa_playground](https://github.com/Srotrekl/llm_qa_playground)
Tests of LLM behaviour against selected OWASP LLM Top 10 risks: prompt injection, jailbreak, PII leakage and hallucination.

- 111 tests, run against a local Ollama model (llama3.2:1b)
- CI runs lint, evaluator unit tests and API tests. Behaviour tests are run locally.

> Stack: `pytest` · `httpx` · `Pydantic` · `Ollama` · `Allure` · `GitHub Actions`

### [restful-booker-api-tests](https://github.com/Srotrekl/restful-booker-api-tests)
REST API tests for the Restful Booker demo API.

- 54 tests: smoke, regression, negative, edge case and data driven
- Response validation with Pydantic, test data from Faker
- CI on Python 3.11, 3.12 and 3.13, plus a Postman collection run with Newman

> Stack: `pytest` · `requests` · `Pydantic` · `Faker` · `Allure` · `Docker` · `GitHub Actions`

### [QA_automation_showcase](https://github.com/Srotrekl/QA_automation_showcase)
UI and REST API tests on SauceDemo and Restful Booker.

- 41 tests with Page Object Model
- Documented bug report for a SauceDemo demo account

> Stack: `pytest` · `Playwright` · `requests` · `Allure` · `GitHub Actions`

### [Security-test-suite](https://github.com/Srotrekl/Security-test-suite)
Security tests for OWASP Juice Shop, an intentionally vulnerable application.

- 102 tests (API and UI) mapped to OWASP Top 10 (2021) categories
- Known findings are tracked as expected failures, so CI flags changes in behaviour

> Stack: `pytest` · `httpx` · `Playwright` · `Docker` · `GitHub Actions`

### Other projects
- [SQL-eshop-testing](https://github.com/Srotrekl/SQL-eshop-testing): PostgreSQL tests with pytest
- [k6-performance-showcase](https://github.com/Srotrekl/k6-performance-showcase): k6 performance test scripts

---

## 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/stepan-rotrekl)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:steverotrekl@gmail.com)

---

*Open to QA / Test Engineer roles, Czech Republic and remote*
