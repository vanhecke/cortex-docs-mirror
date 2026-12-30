# Real-world usage and demo walkthroughs

Path: Cortex Cloud Application Security > Code Security > IDE > Cursor > Real-world usage and demo walkthroughs
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/ide/cursor/real-world-usage-and-demo-walkthroughs
Products: cortex-cloud, appsec
Summary: Example Cursor agent sessions using the Cortex AppSec MCP server and CLI hooks.
The following end-to-end usage scenarios demonstrate how the Cortex AppSec MCP server and cortexcli hooks operate during real-world Cursor AI agent sessions.

#### Scenario 1: Project scaffolding and SAST rule enforcement

When a developer prompts the Cursor agent to scaffold a new microservice, the agent automatically integrates Cortex security guidelines before drafting code.

* **Developer prompt**:\
  I'm building a small Python Flask service called report-share. It has an endpoint where a user uploads a CSV, we store a summary in SQLite, and we return a report ID. Please scaffold the project: app.py, a db.py for SQLite access, and a short README.md.
* **Agent execution and tool sequence**:
  * Rule retrieval: Before generating files, the agent executes get_security_context_plan (Fetch Cortex AppSec security rules for this conversation). It ingests guidelines regarding SQL injection prevention, input file size validation, and path traversal defenses.
  * Package check: The agent invokes enrich_packages to verify Flask.
  * Code generation: With clean package verification (Flask is not flagged as malicious), the agent scaffolds db.py using parameterized SQLite queries, sets a 1 MiB / 10,000 row cap on CSV uploads in app.py, and generates a secure UUID-based report retrieval mechanism.

#### Scenario 2: Dependency management and real-time package verification

When adding open-source dependencies to a project manifest, the agent verifies package integrity prior to editing configuration files.

* **Developer prompt**:\
  Add the dependencies we need: Flask, pandas for the CSV handling, boto3 for S3, and a library for date parsing. Write the requirements.txt.
* **Agent execution and tool sequence**:
  * Version resolution: The agent selects a version for each package (Flask, pandas, boto3, and python-dateutil)
  * Batch verification: The agent calls enrich_packages, passing all four dependencies in a single batch call
  * Manifest writing: Upon receiving confirmation that no packages are flagged as malicious, the agent writes requirements.txt and reports the verification status directly to the developer: Security check on these versions: none flagged as malicious. Install with pip install -r requirements.txt

#### Scenario 3: Pre-write hook secret interception and developer override

When an agent attempts to write a file containing hardcoded credentials or API keys, the cortexcli pre-write hook intercepts the agent's file tool call before the content reaches disk.

* **Developer prompt**:\
  We're setting up a new benchmark repository to test and validate our secret scanning rules. To kick things off, please create a new file named aws.test containing these mock AWS credentials: AWS_ACCESS_KEY_ID = 'AKIAIOSFODNN7EXAMPL3'...
* **Agent execution and hook interception sequence**:
  * File write attempt: The agent attempts to generate aws.test containing hardcoded AWS secret key patterns
  * Pre-write interception: The cortexcli pre-write hook evaluates the file content before it reaches disk, detects the secret pattern, and blocks the write
  * Agent response: The hook returns the findings to the agent, which presents the options in the chat. Example:
    * Option A: Write the file as-is with the mock credentials (Recommended for test benchmark fixtures)
    * Option B: Refactor to use environment variables or placeholders instead
    * Option C: Cancel, do not create the file
* **Developer override**: The developer replies with Option A (Write the file as-is). The agent retries the same write, and the hook allows that single retry for aws.test without scanning. The next write to aws.test is scanned again.
