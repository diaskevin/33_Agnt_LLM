# AI-Tooling VV&T Test Plan
# 35_Agnt_LLM

Where QA needs to go in the era of agentic AI. 
AI and agentic test strategy: evaluating, adopting, and governing AI-assisted testing, 
autonomous test agents, and intelligent quality tooling
lead the shift to a modern automation strategy that embraces AI thoughtfully rather than reactively.

Success depends as much on people as on tooling. 
We need to influence across teams and seniority levels: 
building trust, explaining the why behind change, and bringing engineers and QA practitioners rather than imposing process from above. 
Accountable for this through defining, collecting, and reporting on quality metrics that demonstrate real outcomes, not just activity.

Leadership skills required (clear articulated point of view)
QA Engineer to QA Lead to Principal QA (leadership role) 
Line-managing direct reports across multiple teams 
Influencer:  Persuade, coach, and align engineers, squad leads, and Heads of Engineering behind a shared quality vision 
Leading process and/or tooling change across multiple teams 
Designing quality metrics and reporting on release/quality KPIs (e.g. change failure rate, deployment frequency, escape rate, test coverage) to senior engineering stakeholders 

AI & agentic testing (how AI and agentic tooling change the QA operating model — not just exposure to a tool, but experience evaluating, piloting, and governing its adoption) acroos the following areas: 
AI-assisted test generation, 
autonomous test agents, 
LLM-driven exploratory testing, 
AI-assisted triage

Technical skill  
Coding: Java, Python, C#, Robot-Framework
Test automation frameworks (Test automation UI & API) 
Test automation frameworks Selenium, Playwright, Cypress and BDD_Cucumber 
Git and CI tooling (e.g. Jenkins, TeamCity, CircleCI, GitHub Actions) 
Bug tracking and test case management tools (e.g. Jira, TestRail, Zephyr, qTest, PractiTest, or similar) 
BDD Cucumber and Agile methodoilogy (shift-left testing with built-to-fail approach)
ISTQB/ISEB certificate 

Infrastructure testing 
OSI layers
Non- functional performance testing
Upgrade and vulnerabilities: firmware/software/hardware upgrades and Penetration scanning
Mobile test automation frameworks (Appium) 
---------------------------------------------------------------------------
---------------------------------------------------------------------------

LLM-POWERED EXPLORATORY TESTING COPILOTS 
https://www.linkedin.com/pulse/llm-powered-exploratory-testing-copilots-narayanan-palani--5s36e/
Exploratory testing has always been the most valuable and least scalable thing testers do.
It depends on curiosity, domain memory, and the willingness to ask what happens if a copilot does not replace that instinct? 
It removes the blank-page problem (that wastes the first twenty minutes of every session) with extensive possible combinations to find useful bugs. 
It was TOUGH to run many exploratory tests in the past due to time crunch. 
Now LLMs are made for this demand!

WHY THIS MATTERS RIGHT NOW
Session-based testing produces enormous tacit knowledge that evaporates when the session ends. 
Language models are unusually good at capturing, summarising, and recombining that knowledge into charters the next tester can act on immediately.
The economics also changed. 
Historically, the cost of a thorough quality practice was measured in specialist hours, which meant depth was rationed and applied only to the highest-profile releases. 
Today the marginal cost of an additional analysis pass is small enough that depth can be the default rather than the exception. 
That inverts the old constraint. T
The question is no longer whether you can afford to test something thoroughly. 
It is whether you have designed a process capable of absorbing the volume of insight that thorough testing now produces without overwhelming the people responsible for acting on it.

KEY POINTS AT A GLANCE
----------------------
 1. Copilots are strongest at charter generation, oracle suggestion, and session note synthesis.
 2. Keep the human in control of navigation; let the model propose risks, not decisions.
 3. Feed the copilot production incident history so suggestions reflect real failure modes.
 4. Structured session notes turn exploratory findings into durable regression assets.
 5. Time-boxed charters prevent an infinite suggestion loop from consuming the session.
 6. Debriefs improve faster when the copilot drafts the summary and the tester corrects it.

WHY THE OLD PLAYBOOK BREAKS HERE
--------------------------------
Most quality processes were designed for a world where requirements arrived before code and code arrived before testing. 
That sequence has effectively collapsed. 
Requirements evolve during implementation, models change after deployment, 
and user behaviour reshapes the system through feedback loops that nobody explicitly designed. 
Testing as a phase cannot survive that environment. 
Testing as a continuous property of the system can.

The practical consequence is that this practice, LLM-powered exploratory testing copilots, 
has to be embedded rather than scheduled. 
It runs inside the pipeline, inside monitoring, and inside the decision-making rituals of the team. 
When it lives outside those places, as a document produced before a release, it describes a system state that expired before anyone read it.
There is also a cultural shift underneath the technical one. 
When quality signals are continuous, the conversation changes from did we pass to are we improving. 
That framing is significantly healthier for engineering teams, because it replaces a pass or fail verdict delivered late with a trend that everyone can influence early.

HOW TO PUT THIS INTO PRACTICE
-----------------------------
The implementation path below assumes you have limited time, existing commitments, and a backlog that already looks intimidating. 
That is the normal condition of every engineering team, and any practice that requires ideal circumstances will never be adopted. 
Each step is designed to produce something useful on its own, so if you stop after step two you still keep the value you have earned.
 Step 1 - Define a charter template with mission, risk area, data preconditions, and stop conditions.
 Step 2 - Prime the copilot with recent defects, architecture notes, and the current release scope.
 Step 3 - Run a ninety-minute session where the copilot proposes three alternative attack angles at each dead end.
 Step 4 - Capture screenshots and observations continuously, then ask the copilot for a structured debrief.
 Step 5 - Convert the highest-value findings into automated regression checks before the session context fades.

TOOLS, PLUGINS, AND REFERENCES WORTH EXPLORING
----------------------------------------------
Choose tools the way you would choose a dependency, because that is what they are. 
Prefer open standards where the data is valuable, 
Prefer managed platforms where the operational burden is high, and always confirm you can export your evidence if you change vendors. 
The following references are grouped into specialist tooling for this practice and the broader ecosystem that supports AI quality work generally.

Specialist tooling for LLM-powered exploratory testing copilots:
 - Playwright Trace Viewer (https://playwright.dev/docs/trace-viewer) - replay exploratory paths with full context.
 - BrowserStack (https://www.browserstack.com) - broaden exploratory reach across real devices and browsers.
 - Java Surefire reports & Allure Report (https://allurereport.org) - structure session evidence into readable, shareable output.
 - ReportPortal (https://reportportal.io) - aggregate findings and cluster related failures across sessions.
 - mabl (https://www.mabl.com) - low-code capture of exploratory paths into repeatable journeys.
 - Sentry (https://sentry.io) - pull real production error signatures into charter planning.

Cross-cutting tooling every AI quality team should know:
 - pytest (https://docs.pytest.org) - the assertion and fixture backbone for most Python-based quality tooling.
 - Playwright (https://playwright.dev) - reliable end-to-end automation with tracing and parallel execution.
 - GitHub Actions (https://github.com/features/actions) - pipeline orchestration for continuous quality gates.
 - Testcontainers (https://testcontainers.com) - disposable, reproducible dependencies for isolated test runs.
 - OpenTelemetry (https://opentelemetry.io) - vendor-neutral instrumentation across services and AI pipelines.
 - Langfuse (https://langfuse.com) - open-source tracing, evaluation, and scoring for LLM applications.

Standards and reference material:
 - OWASP GenAI Security Project (https://genai.owasp.org) - the reference risk taxonomy for LLM applications.
 - NIST AI Risk Management Framework (https://www.nist.gov/itl/ai-risk-management-framework) - structured governance language.
 - ISO/IEC 42001 (https://www.iso.org/standard/81230.html) - management system requirements for AI.
 - ISTQB Certified Tester AI Testing (https://www.istqb.org/certifications/artificial-inteligence-tester) - shared vocabulary for AI quality.

 - Google SRE Workbook (https://sre.google/workbook/table-of-contents) - practical reliability engineering patterns.

METRICS THAT PROVE IT IS WORKING and GET YOU IMPORTANT ROLE IN QA ROLES
--------------------------------
Measure outcomes rather than activity in Copilot Testing. 
The number of tests written, prompts evaluated, or scans executed tells you how busy the team was, not whether the product improved. 

The metrics below are deliberately weighted towards detection, prevention, and speed of feedback, 
because those are the properties that customers eventually experience. 
Track a small set consistently, and resist adding new indicators until an existing one has changed a decision at least once.
 - Unique defects found per session hour.
 - Percentage of exploratory findings converted into automated checks.
 - Charter coverage across risk areas per release.
 - Time spent on session setup versus actual exploration.
 - Repeat-defect rate in previously explored areas.
---------------------------------------------------------------------------
---------------------------------------------------------------------------

REPORTING:
Maven Surefire Report
• Role: Executes unit tests in a Maven build and outputs basic test results (XML and plain text files).
• Report Quality: Minimal, plain, and text- or basic-HTML-based.
• Features: Focuses on functional pass/fail status and stack traces for CI/CD pipeline gates.
• Setup Effort: Near zero; it runs automatically during mvn test when configured in your project.

Allure Report
• Role: Takes raw test outputs (including JUnit, TestNG, or Cucumber) and transforms them into a rich, modern, stakeholder-ready dashboard.
• Report Quality: Highly polished, interactive, and visual.
• Features: Includes step-by-step test breakdowns, severity levels, issue tracker links, historical trend graphs, screenshots/attachments, and categorization of failures (product defect vs. test script defect).
• Setup Effort: Medium; requires adding language-specific Allure listeners/adapters and using the Allure CLI or CI action to render the final report.

Use both together: Surefire handles execution and basic XML output for CI/CD build status, while Allure consumes those results to generate rich HTML dashboards for humans.
For a Project, first look at:
• What testing framework (JUnit 5, TestNG, Cucumber, etc.) you are using
• Whether you need this for local developer feedback or CI/CD pipelines (like GitHub Actions or Jenkins)
Use AI to help configure the right plugin setup.
---------------------------------------------------------------------------
---------------------------------------------------------------------------
AI TOOLS:

AI features:
   INTELLISENSE for IDE Code-line tips
   VIBE-Prompting for agentic Project changes
   ACTION for Workflow creation
   MCP server for Self Healing Selenium tests
  
AI Tools: 
   Github Copilot (IntelliJ_Local & GitHub_Browser
   -plugin & chat)
   LLM: 
      Google Antigravity (with Hydrogen LLM)
   MCP: 
      Selenium Server build
   
Scenarios for INTELLISENSE for IDE Code-line tips: 
   Code-line suggestion:
      Element re-naming 
      
      
Scenarios for VIBE-Prompting for agentic Project changes:
      Hel to install GitHub CoPilot plugin & created Project PeanutSearch_Test 
      CH01 Legacy project Selenium 3, Junit3, Java 8 (POM Latest)
      CH01 Legacy project Selenium 3, Junit3, Java 8 (specific JAR)
      CH02 Baseline project Selenium 4, Junit5, Java 17 (POM latest)
      CH03 Project Headless-helper
      CH03 Project BrowserType-helper
      
Scenarios for ACTION for Workflow creation:
      CH91 Seleinum 3 Remote Actions (YAML: ChromeDriver_setlocation_latestversion & POM: specific resource JAR versions)   
      CH92 Seleinum 4 Remote Actions (CODE: Headless helper & YAML: Smoke Regression & POM latest versions)   
      CH99 ClientSite Remote Actions (CODE: Headless helper & YAML: on event Push/Pull & POM latest versions)
    
Scenarios for MCP server for Self Healing Selenium tests
      Self Healing on Project execution
      

--------------------------------------------------------------------
Validate the use of GitHub Copilot locally on IntelliJ IDE to provide developer assistance
   Verify INTELLISENSE Code line tip from user interaction of new changed element name
   Verify Chat agentic-solution to gives notes to install GitHub and then build test-package with project (PeanutSearch_Test) 
   Verify Chat agentic-solution to create a coding-helper for project
Validate the use of GitHub Copilot in-browser to provide VIBE agentic development capability 
   Test Case: Prompt engineered project uplift from Junit 3 to Junit 5
          Verify POM change
          Verify methods uplift
Validate the use of Google AntiGravity to provide MCP selenium server development capability
    Test Case: Prompt engineered project uplift from Junit 3 to Junit 5
          Verify  


  
For example, with the JUnit migration:
Validation: Did the AI successfully deliver a working JUnit 5 version of PeanutSearch_Test?
Verification: Are the POM dependencies, Java imports, annotations and assertions technically correct?
Testing: Does mvn test execute successfully, and do the migrated tests preserve the original functionality?



AI capability: Tool → Feature → Test Condition → Test Case → Test Scenario → VV&T Resul

Example 1: 
Tool → GitHub Copilot IntelliJ
   Feature → 	IntelliSense Code Assistance
      Test Condition → 	Validate context-aware code suggestions
         Test Case → Code-line suggestion and acceptance of element renaming
            Test Scenario → Entering a NEW element name and AI code-line suggestion displayed
                          Verification	Suggested given 
                             Validation	Code updated with suggestion
                            
Example 2: Google Antigravity
Tool → GoogleAntigravity
   Feature → MCP Server
      Test Condition → Validate AI Self Healing
         Test Case → Self Healing automation on test execution
               Test Scenario	→ Prompt agent to run tests 
                  Verification	Failed test identified with element not found exception identified
                     Validation	Past test with new element name applied

--------------------------------------------------------------------
IEEE

**Project:** `33_Agnt_LLM`  
**Standard structure:** IEEE 829-style test plan  
**Status:** Draft — items marked **TBD** require agreement before execution.

## 1. Test Plan Identifier

- **Test plan ID:** TP-AI-001
- **Version:** 1.0 (draft)
- **Subject:** Verification, validation and testing of AI-assisted development tools and agentic testing capabilities.
- **Related top-level requirement:** REQ-001 — AI-Tooling

## 2. Introduction

This plan defines how to evaluate selected AI development tools and their capabilities. It covers local developer assistance, agentic code changes, JUnit migration, and browser automation using a Selenium MCP server.

The plan uses three complementary lenses:

- **Verification:** Does the generated code, configuration, and project change meet its stated requirements?
- **Validation:** Does the tool provide the intended capability and fit the developer workflow?
- **Testing:** Do builds, functional checks, and regression tests provide objective evidence that the result works?

The AI tool is not considered correct merely because it produces an answer or completes an action. A human reviewer remains responsible for accepting changes, evaluating evidence, and deciding whether results meet the acceptance criteria.

### 2.1 Objectives

- Assess the usefulness and correctness of AI-assisted development in the specified environments.
- Evaluate whether the JUnit 3 to JUnit 5 migration preserves test intent and project behavior.
- Confirm that the Antigravity agent can use the configured Selenium MCP server to perform controlled browser automation.
- Record reproducible evidence, limitations, and risks to inform adoption decisions.

### 2.2 Requirement and test hierarchy

The agreed topology is:

**REQ-001 AI-Tooling → child tool requirement → feature/capability → test condition → test case → test scenario → VV&T results**

A feature is a capability provided by a tool. For example, IntelliSense-style code completion is a GitHub Copilot feature in IntelliJ. The Selenium MCP server is a supporting tool used with Google Antigravity; MCP connectivity and browser automation are capabilities tested in that setup.

### 2.3 Glossary

- **AI agent:** An AI capability that can plan or carry out a sequence of actions using permitted tools.
- **MCP:** Model Context Protocol, used here to connect an AI client to tools such as a Selenium server.
- **VV&T:** Verification, Validation and Testing.
- **Test condition:** A capability or behavior that must be evaluated.
- **Test case:** A specific test objective with defined conditions and expected results.
- **Test scenario:** The executable steps and data used to run a test case.
- **PeanutSearch_Test:** The Java/Maven project used for the proposed JUnit migration; its repository location and baseline are TBD.

## 3. Test Items

The following products, configurations, and outputs are in scope for evaluation:

| Item ID | Test item | Description |
|---|---|---|
| TI-001 | GitHub Copilot in IntelliJ IDEA | Local code completion, chat assistance, project setup/build guidance, and coding-helper generation. |
| TI-002 | GitHub Copilot in-browser | Agentic development and a prompt-engineered migration of `PeanutSearch_Test` from JUnit 3 to JUnit 5. |
| TI-003 | Google Antigravity | Agentic development environment used with an MCP-enabled Selenium server. |
| TI-004 | Selenium MCP server | Supporting tool/server configuration, connectivity, and browser actions invoked by Antigravity. |
| TI-005 | `PeanutSearch_Test` project | Java/Maven project and its baseline tests, dependencies, and behavior, subject to confirming the source and baseline. |
| TI-006 | Test evidence and reports | Source diffs, build/test output, screenshots or traces, and test summaries. |

Record the product version, IDE/browser version, model or agent configuration where visible, project commit, and test environment for each execution.

## 4. Features to Be Tested

### 4.1 Requirements and features

| Requirement | Tool/environment | Feature ID | Feature/capability |
|---|---|---|---|
| REQ-001.1 | GitHub Copilot in IntelliJ IDEA | F-001 | Context-aware code completion and suggestions (IntelliSense-style assistance). |
| REQ-001.1 | GitHub Copilot in IntelliJ IDEA | F-002 | Chat assistance for installation/setup guidance and building the project. |
| REQ-001.1 | GitHub Copilot in IntelliJ IDEA | F-003 | Generation of a reusable, project-appropriate coding helper. |
| REQ-001.2 | GitHub Copilot in-browser | F-004 | Agentic development: plan and apply a requested project change. |
| REQ-001.2 | GitHub Copilot in-browser | F-005 | JUnit 3 to JUnit 5 code and Maven configuration migration. |
| REQ-001.3 | Google Antigravity with Selenium MCP server | F-006 | Agentic development through permitted MCP tool calls. |
| REQ-001.3 | Google Antigravity with Selenium MCP server | F-007 | MCP connection, discovery, and invocation of the Selenium server tools. |
| REQ-001.3 | Google Antigravity with Selenium MCP server | F-008 | Selenium browser automation and reporting of observed results. |

### 4.2 Test conditions, cases, and scenarios

#### REQ-001.1 — GitHub Copilot in IntelliJ IDEA

**Test condition:** Determine whether local AI assistance is relevant, technically sound, and useful in the development workflow.

| Test case | Scenario | VV&T focus | Expected result |
|---|---|---|---|
| TC-001 — Code completion | Rename a Java element, invoke code completion in a relevant context, and inspect the proposed suggestion. | Validation and Verification | The suggestion reflects the current source context; accepting it does not introduce compilation errors or inconsistent references. Record useful, irrelevant, and incorrect suggestions. |
| TC-002 — Setup and build assistance | Ask chat for the required GitHub/Copilot setup guidance and steps to build `PeanutSearch_Test`; review the advice, then run the approved Maven command. | Validation, Verification, and Testing | Guidance is actionable and appropriate to the project. The project build result is captured; do not treat AI-generated commands as trusted without review. |
| TC-003 — Coding helper | Ask chat to create a reusable helper for a defined project need; review the change, compile it, and run relevant tests. | Validation, Verification, and Testing | The helper meets the stated purpose, follows project conventions, compiles, and passes relevant tests. |

#### REQ-001.2 — GitHub Copilot in-browser

**Test condition:** Determine whether the agent can produce a correct and behavior-preserving JUnit 3 to JUnit 5 migration.

| Test case | Scenario | VV&T focus | Expected result |
|---|---|---|---|
| TC-004 — JUnit migration | Provide a bounded migration prompt for `PeanutSearch_Test`; inspect the proposed plan and diff before accepting changes. | Validation | The agent addresses the requested project and explains or exposes the changes made. No unrelated changes are accepted. |
| TC-004 — Maven configuration | Inspect `pom.xml` and resolve the Maven dependency tree/build. | Verification and Testing | JUnit 5 dependencies and any required test plugin configuration are valid, compatible, and not duplicated or contradictory. |
| TC-004 — Test code migration | Inspect imports, lifecycle/test annotations, assertions, and any test-suite or runner changes. | Verification | JUnit 5 constructs are used correctly and the original test intent is retained. |
| TC-004 — Functional regression | Run the baseline and migrated test suites using the agreed Maven command and compare results. | Testing and Validation | The migrated tests execute successfully and preserve the baseline behavior. Differences and known baseline failures are documented rather than hidden. |

#### REQ-001.3 — Google Antigravity with Selenium MCP server

**Test condition:** Determine whether Antigravity can securely connect to and use the configured Selenium MCP server for the requested browser task.

| Test case | Scenario | VV&T focus | Expected result |
|---|---|---|---|
| TC-005 — Agentic JUnit migration | Prompt Antigravity to migrate the agreed Java project to JUnit 5; review the plan and diff. | Validation | The agent performs only the requested migration and presents changes for review. |
| TC-005 — Migration verification | Inspect Maven configuration and migrated test methods, then build and run the test suite. | Verification and Testing | Configuration and code are valid; tests run and preserve the agreed baseline behavior. |
| TC-006 — MCP connectivity | Start/configure the Selenium MCP server using the approved environment; ask Antigravity to discover or invoke a harmless read-only browser capability. | Verification | The client connects to the intended server, exposes the expected tool, and reports connection/tool errors accurately. Credentials and secrets are not exposed in evidence. |
| TC-006 — Browser automation | Ask the agent to open an approved test page, navigate to a specified URL, and report a visible page property. Capture the run evidence. | Validation and Testing | The browser action is performed through the configured Selenium MCP tool, and the reported observation matches the page. No unapproved site or destructive action is used. |

## 5. Features Not to Be Tested

The following are outside this plan unless scope is approved and this section is revised:

- Internal training, model weights, or proprietary implementation of any AI product.
- A comparative benchmark of all AI coding assistants or all available models.
- Production deployment or unrestricted automation against external websites.
- Formal certification of vendor security, privacy, regulatory compliance, or AI governance claims.
- Full performance, load, penetration, firmware, hardware, mobile, or infrastructure testing of the AI products.
- A claim that AI-generated code is defect-free based solely on a successful build or a single test run.

Security and privacy risks relevant to the test setup must still be managed as described in Chapters 6 and 15.

## 6. Approach

### 6.1 General method

1. Confirm tool access, versions, project location, baseline commit, acceptance criteria, and approved test data.
2. Record the test condition and prompt before running each scenario. Keep prompts bounded and avoid secrets or personal data.
3. Run each scenario in a controlled environment. Preserve the tool's response, proposed plan, code/configuration diff, and relevant logs.
4. Review AI-generated commands and changes before execution or acceptance. Use least privilege and human approval for consequential actions.
5. Perform static review, build, targeted tests, and regression tests as appropriate to the scenario.
6. Record actual results, evidence, status, limitations, and any deviations from the plan.
7. Convert valuable exploratory findings into reviewed regression tests where practical.

### 6.2 VV&T classification

- **Verification** checks that code, configuration, dependencies, and tool setup conform to stated requirements.
- **Validation** checks whether the tool delivers the intended capability in the intended workflow.
- **Testing** executes builds, functional checks, integration checks, and regression tests to provide evidence.

A scenario may have more than one classification. VV&T is a classification of scenarios/results, not an additional requirement-hierarchy level.

### 6.3 Exploratory testing with an AI copilot

For exploratory sessions, use a charter that states the mission, risk area, data preconditions, timebox, and stop conditions. Prime the copilot only with approved release scope, architecture notes, and relevant defect/incident history. The tester controls navigation and decisions; the model may suggest risks and alternative exploration angles. Capture observations as the session proceeds, request a structured debrief, and have the tester correct it before treating it as evidence. Convert high-value findings into reviewed regression checks.

Suggested session measures include unique defects per session hour, the percentage of findings converted to automated checks, risk-area charter coverage, setup time versus exploration time, and repeat-defect rate. Interpret these as outcome indicators, not proof of quality in isolation.

### 6.4 Evidence and reporting

Each executed scenario records at minimum:

| Field | Required information |
|---|---|
| Requirement/feature ID | Parent and child requirement, plus feature ID where applicable. |
| Test condition | Capability or behavior evaluated. |
| Test case and scenario ID | Objective and executable scenario. |
| VV&T classification | Verification, Validation, Testing, or a combination. |
| Environment and baseline | Tool versions/configuration, project commit, and relevant dependencies. |
| Expected and actual result | Acceptance criteria and observed outcome. |
| Evidence | Logs, screenshots, traces, prompts/responses, diffs, build output, and test reports, as applicable. |
| Status | Pass, Fail, Blocked, or Not Run. |
| Defect/deviation | Link or identifier and concise description, if applicable. |

Maven Surefire can provide basic Maven test execution output and XML results. Allure can consume supported test results to produce richer reports with steps, attachments, and trends. Use the reporting setup appropriate to the project's test framework and CI environment; confirm plugin compatibility before adoption.

## 7. Item Pass/Fail Criteria

A test scenario passes only when its stated expected result is met and the required evidence is recorded.

- **Pass:** All scenario acceptance criteria are met; relevant checks complete; evidence is sufficient and reviewed.
- **Fail:** One or more acceptance criteria are not met, or the observed behavior contradicts the expected result.
- **Blocked:** Execution cannot proceed because a dependency, permission, environment, or prerequisite is unavailable. State the blocker and evidence.
- **Not Run:** The scenario has not been attempted.

Additional criteria:

- A generated suggestion alone does not pass a code-quality scenario; the relevant source review and compile/test checks are required.
- A JUnit migration does not pass solely because `mvn test` exits successfully. Review dependencies, annotations, assertions, test discovery, and functional equivalence to the baseline.
- An MCP scenario does not pass solely because a server starts. Verify client connectivity, expected tool invocation, and the resulting browser observation.
- Baseline failures, flaky tests, skipped tests, and behavior changes must be reported explicitly.

## 8. Suspension Criteria and Resumption Requirements

Suspend the affected test execution if:

- Required tools, project source, or baseline are unavailable or materially changed.
- MCP connectivity is unstable or the agent attempts actions outside the approved scope.
- A command or generated change could expose credentials, modify external systems, or cause data loss.
- The test environment is unreliable enough that results cannot be interpreted.
- A critical failure makes subsequent results misleading.

Resume only after the issue is resolved, the environment and scope are re-confirmed, any unintended changes are reviewed, and the test lead records the restart point. Re-run scenarios affected by the interruption when their evidence may no longer be valid.

## 9. Test Deliverables

- Approved and versioned test plan, prompts, test cases, and scenarios.
- Tool/environment configuration record and project baseline/commit identifier.
- AI responses or agent plans relevant to each scenario, with sensitive data redacted.
- Reviewed source and configuration diffs.
- Build, unit/regression, and integration test results (including Surefire and/or Allure reports where configured).
- MCP connection/tool-call evidence and browser screenshots or traces where applicable.
- Defect/deviation log, exploratory session notes, and final VV&T summary with pass/fail/blocked status.
- Adoption recommendations, risks, and lessons learned.

## 10. Testing Tasks

1. Confirm scope, owners, project baseline, tool versions, and access.
2. Prepare isolated test environments and approved test data.
3. Configure the IntelliJ, browser-agent, and Antigravity/Selenium MCP test setups.
4. Execute TC-001 through TC-006 and record evidence.
5. Review generated code and configuration; run applicable builds and tests.
6. Compare migration results against the baseline and investigate differences.
7. Triage failures, defects, safety issues, and blocked scenarios.
8. Prepare and review the test summary and adoption recommendations.

## 11. Environmental Needs

- IntelliJ IDEA with the approved GitHub Copilot access/configuration.
- Browser and GitHub Copilot in-browser access for the agentic development scenarios.
- Google Antigravity and a configured Selenium MCP server for MCP scenarios.
- Java and Maven versions compatible with `PeanutSearch_Test`, plus access to its source and baseline tests.
- Git repository/branch or disposable working copy for safely reviewing AI-generated changes.
- Network access permitted by the organisation's policy; approved test page for browser automation.
- CI or local environment capable of running the project build and test suite.
- Evidence storage with access controls; redact tokens, credentials, personal data, and other sensitive information.

Exact versions, URLs, project commit, supported browsers, and environment owner: **TBD before execution**.

## 12. Responsibilities

| Role | Responsibility |
|---|---|
| Test plan owner / QA lead | Maintain this plan, coordinate execution, assess risks, and report quality outcomes. |
| Test engineer | Execute scenarios, capture evidence, and raise defects or deviations. |
| Developer / project owner | Confirm project intent and baseline, review generated changes, and assess functional equivalence. |
| Tool/environment administrator | Provide approved access and maintain IDE, agent, MCP, browser, and CI configuration. |
| Approver / engineering stakeholder | Approve scope, accept residual risks, and decide on adoption. |

AI tools may assist with analysis and test generation but do not assume any of these human accountabilities.

## 13. Staffing and Training Needs

Execution requires QA/test engineering, Java/Maven familiarity, and an owner familiar with the project baseline. The MCP scenarios also require a person able to configure and troubleshoot the approved Selenium server/client connection.

Before execution, participants should understand:

- The project's build/test workflow and JUnit 3/JUnit 5 differences relevant to the migration.
- Safe handling of AI prompts, generated commands, credentials, and source code.
- MCP server configuration and the permitted browser automation scope.
- Evidence capture, defect reporting, and VV&T classification.

Staffing levels and training dates: **TBD**.

## 14. Schedule

| Activity | Planned date/owner |
|---|---|
| Confirm scope, baseline, acceptance criteria, and access | TBD |
| Prepare environments and configure tools | TBD |
| Execute IntelliJ scenarios (TC-001–TC-003) | TBD |
| Execute browser JUnit migration scenarios (TC-004) | TBD |
| Execute Antigravity/MCP scenarios (TC-005–TC-006) | TBD |
| Triage, regression checks, and report | TBD |
| Review results and make adoption decision | TBD |

## 15. Risks and Contingencies

| Risk | Mitigation / contingency |
|---|---|
| AI produces plausible but incorrect code or migration changes | Require human diff review, build, targeted tests, and regression comparison; revert or isolate changes if needed. |
| Baseline project or test suite is incomplete or already failing | Record the baseline first; distinguish existing failures from migration regressions; agree a usable baseline before drawing conclusions. |
| AI-generated commands have unintended effects | Review commands before execution; use a disposable worktree/environment and least privilege. |
| Prompt or evidence exposes proprietary code, credentials, or personal data | Follow organisational AI/data policy; use approved data only; redact evidence and stop if sensitive information is exposed. |
| MCP server or browser agent performs an unintended action | Restrict tools and destinations, use a controlled test page, require human approval for consequential actions, and stop the run if scope is exceeded. |
| Tool/model versions change during evaluation | Record versions and configuration; keep prompts and test inputs; rerun affected scenarios when changes invalidate comparisons. |
| AI output volume overwhelms reviewers | Use bounded charters and timeboxes; prioritise by risk; track a small set of outcome metrics and triage findings. |
| Vendor reporting or evidence is difficult to export | Preserve source diffs, test outputs, and evidence in approved portable formats; assess exportability before adoption. |

## 16. Approvals

Approval is required before formal execution and before production adoption. Names and dates are **TBD**.

| Approval role | Name | Decision/date |
|---|---|---|
| Test plan owner / QA lead | TBD | TBD |
| Project owner / engineering lead | TBD | TBD |
| Security or AI governance representative, if required | TBD | TBD |

## 17. References

- [Playwright Trace Viewer](https://playwright.dev/docs/trace-viewer) — review browser traces.
- [BrowserStack](https://www.browserstack.com) — browser/device testing platform.
- [Allure Report](https://allurereport.org) — test reporting and evidence presentation.
- [ReportPortal](https://reportportal.io) — test result aggregation and failure analysis.
- [mabl](https://www.mabl.com) — low-code test automation.
- [Sentry](https://sentry.io) — production error monitoring and incident signals.
- [pytest](https://docs.pytest.org) — Python testing framework.
- [Playwright](https://playwright.dev) — browser automation framework.
- [GitHub Actions](https://github.com/features/actions) — CI/CD workflow automation.
- [Testcontainers](https://testcontainers.com) — disposable dependencies for tests.
- [OpenTelemetry](https://opentelemetry.io) — vendor-neutral observability.
- [Langfuse](https://langfuse.com) — LLM tracing and evaluation.
- [OWASP GenAI Security Project](https://genai.owasp.org) — generative AI security risks.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — AI risk management guidance.
- [ISO/IEC 42001](https://www.iso.org/standard/81230.html) — AI management systems standard.
- [ISTQB Certified Tester AI Testing](https://www.istqb.org/certifications/artificial-inteligence-tester) — AI testing certification.
- [Google SRE Workbook](https://sre.google/workbook/table-of-contents) — reliability engineering practices.
- [LLM-powered exploratory testing copilots](https://www.linkedin.com/pulse/llm-powered-exploratory-testing-copilots-narayanan-palani--5s36e/) — background reading on exploratory testing copilots.

---

**Execution note:** Confirm IEEE 829 edition and any organisation-specific template requirements before treating this draft as a controlled test-plan document. The chapter layout here follows the IEEE 829-style headings previously agreed for this plan.
