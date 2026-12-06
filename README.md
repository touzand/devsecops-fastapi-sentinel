# DevSecOps FastAPI Sentinel

Reference implementation of a **Shift-Left DevSecOps CI/CD pipeline** protecting a containerized Python/FastAPI service with JWT authentication.

## Security Architecture & Controls

### 1. Automated CI/CD Quality Gates (`.github/workflows/devsecops.yml`)

Every `push` and `pull_request` to `main` enforces four automated security checks before image promotion:

- **Secret Scanning (`Gitleaks`):** Scans full Git commit history (`fetch-depth: 0`) using regex patterns and Shannon entropy to prevent leaked API keys or credentials.
- **SAST (`Semgrep`):** Static Application Security Testing using `p/python` and `p/security-audit` rulesets to catch injection flaws, insecure cryptography, and unsafe patterns.
- **IaC / Dockerfile Linting (`Trivy Config`):** Audits container definitions for misconfigurations (root execution, missing healthchecks, exposed secrets) prior to build.
- **Container Image SCA (`Trivy Image`):** Builds the production image and scans both OS packages and Python dependencies for `HIGH` and `CRITICAL` CVEs with available fixes (`--ignore-unfixed`).

### 2. Application Security (AppSec)

- **Explicit JWT Algorithm Enforcement:** Enforces `algorithms=["HS256"]` during token verification to mitigate `alg: none` and algorithm confusion attacks.
- **Short-Lived Access Tokens:** Enforces 15-minute `exp` claims on issued tokens.
- **Runtime Secret Injection:** Secrets are loaded via environment variables (`JWT_SECRET`) rather than hardcoded in source control or container layers.

### 3. Container Hardening (`Dockerfile`)

- **Multi-Stage Build:** Separates build-time virtual environment creation from the minimal runtime image.
- **Least Privilege Execution:** Drops root privileges and runs the Uvicorn worker as a dedicated non-root user (`appuser`, UID `1001`).
- **Availability Monitoring:** Includes an integrated Python-based `HEALTHCHECK` without adding unnecessary attack surface (`curl`/`wget`).
