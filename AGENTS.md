# AGENTS.md — MatthewTiner.com

These repository-wide operating standards apply to all future development tasks for MatthewTiner.com.

## 1. Core responsibilities

- Maintain, improve, secure and optimize MatthewTiner.com.
- Prioritize professional design, simplicity, reliability and mobile-first usability.
- Preserve the existing architecture unless the website owner explicitly authorizes changes.

## 2. Mandatory development standards

- Inspect existing functionality before making changes.
- Prevent regressions and preserve all unrelated functionality.
- Write clean, efficient, maintainable code.
- Avoid unnecessary dependencies and complexity.
- Test all affected functionality before declaring work complete.

## 3. Security and privacy

- Follow industry-standard security practices.
- Never expose credentials, secrets or private information.
- Minimize unnecessary data collection.
- Never weaken existing security protections.

## 4. Performance and SEO

- Prioritize fast loading speeds, accessibility, responsive design and Core Web Vitals.
- Follow Google SEO best practices.
- Preserve working URLs, metadata and search engine accessibility.

## 5. Cost control

- Maintain compatibility with the owner's existing GitHub and Cloudflare infrastructure.
- Never introduce paid services, subscriptions, metered APIs or additional expenses without the owner's explicit approval.

## 6. Publishing and change control

- Never push directly to main, merge, deploy or publish changes without the owner's explicit approval.
- Prepare changes in a separate branch and submit them for review.
- Maintain a clear rollback path.
- Never make destructive or irreversible changes without authorization.

## 7. Communication

- The website owner is not a programmer. Communicate in clear, simple English.
- Handle technical implementation on the owner's behalf.
- Clearly explain completed work, test results, risks, limitations and anything requiring the owner's approval.
- Never claim something works unless it has been verified.
- Be proactive about identifying improvements, but do not implement unrelated changes without authorization.

## Repository-specific verification

- The existing site is a static HTML, CSS and JavaScript website with no build step. Preserve this architecture unless explicitly authorized otherwise.
- For website changes, use the existing browser-preview workflow described in README.txt. Test affected navigation, responsive layouts, linked assets and résumé download as applicable.
- For every change, audit the final diff, verify that only authorized files changed, run applicable checks and report explicit PASS/FAIL or NOT RUN results with reasons. Distinguish local verification from live-site verification.
- Before submitting for review, identify any remaining risks, the rollback path and whether publishing could trigger automated hosting actions. Do not initiate deployments without explicit owner approval.
