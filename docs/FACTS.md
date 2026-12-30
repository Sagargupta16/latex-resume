# Canonical facts (source of truth for all 9 variants + portfolio)

Every disputed number in the audit reconciled here. If a variant or portfolio JSON disagrees, edit them, never this file. INFO.md remains the long-form reference; this file is the short truth table for numeric claims that recruiters check.

Reconciled 2026-07-03 from INFO.md + Credly + verified PR data. Certifications, open source, coding profiles and project numbers re-verified live 2026-10-10, and again 2026-10-18 for the section rework (Credly, `gh api`, each repo's README on main, npm downloads API).

## Identity

| Field | Canonical value |
|---|---|
| Full name | Sagar Gupta |
| Job title on resume | `ProServe (Cloud Consultant) - DevOps/MLOps` (set by Sagar 2026-10-14; use this exact string on every surface) |
| Summary headline (2026-10-18) | The target job title in bold, then `with 2+ years at AWS Professional Services as ProServe (Cloud Consultant) - DevOps/MLOps`. Headlines: general `Cloud, DevOps and MLOps Engineer` (his resume of 2026-12-10; its summary reads `with 2+ years at AWS Professional Services in forward-deployed style delivery with customer engineering teams` and drops the `as ...` clause), devops `DevOps Engineer`, cloud `Cloud Engineer`, mlops `MLOps Engineer`, aiml `ML Engineer`, platform `Platform Engineer`, sde `Software Engineer (full-stack)`, ai-tools `AI Tools & Developer Productivity Engineer`, bigtech `Software Engineer` (bigtech puts the competitive-programming line between the headline and the `Two years at AWS Professional Services as ...` clause). Never `Senior DevOps Consultant` or `Cloud Consultant at AWS` as his title. |
| Job title on portfolio | `ProServe (Cloud Consultant) - DevOps/MLOps at AWS` (`@ AWS` in short labels) |
| Employer | Amazon Web Services (AWS), Professional Services |
| Header line | `Cloud, DevOps and MLOps Engineer`, then `AWS Professional Services`, then the location, on every variant (his resume of 2026-12-10). The Experience role line keeps the exact job title above. |
| Location | `Bengaluru, India` for the header and the current AWS role (his resume of 2026-12-10, after the move in November 2026). The AWS internship (Mar -- Jul 2024) stays `Hyderabad, India`. |
| Disclaimer | `Personal projects and opinions are my own and do not represent Amazon or AWS.` as a footer on every page of every variant (`common/preamble.tex`, in the bottom margin, so it costs no layout space). |
| Email | sg85207@gmail.com |
| Phone | +91-8770532413 |
| Portfolio | https://sagargupta.online/portfolio-react/ |
| GitHub | https://github.com/Sagargupta16 |
| LinkedIn | https://www.linkedin.com/in/sagar-gupta-16-10/ |
| LeetCode | https://leetcode.com/Sagargupta1610/ |

## Text layer (2026-12-22)

The PDF is read by applicant tracking systems and AI tools as often as by people, so `common/preamble.tex` turns off the f ligatures (`Certified` used to extract with a single U+FB01 character and missed keyword searches), never hyphenates, and uses lining figures. Bullets are `\textbullet`. The header prints full `github.com/...` and `linkedin.com/in/...` addresses. The phone stays in the contact line with `\faPhone`: the portfolio web CV (`scripts/resume-tex.js` there) hides it only in that place. Check with `pdftotext -raw`: no U+FB00 to U+FB06 characters and no word split over two lines.

The wording below is the canon for the 8 role variants. `general` says the same facts in plainer words since 2026-12-22.

## Experience: AWS ProServe (Aug 2024 -- Present)

Confidentiality (Amazon/AWS rules, 2026-10-24): never name a customer anywhere (resume text, LaTeX comments, docs, cover letters); use the three descriptors below. Never state a customer's environment, architecture, topology, Regions, programme, timeline, change process, blockers or cost decisions, resource or control counts, compliance frameworks, satisfaction scores, before/after timings or any other customer-specific metric, and never say customer work used AI tools. Each engagement is the role, the descriptor, the dates and 2 to 3 generic bullets about the type of work and skills.

### Enterprise customer (Feb 2026 -- Present)

- Role: `Lead DevOps Consultant, Enterprise customer`, the DevOps and IaC lead. Never `sole DevOps consultant`.
- Bullets (his resume of 2026-12-10; lead line plus 3 sub-bullets): `Own the DevOps and infrastructure as code (IaC) lifecycle for a multi-account AWS landing zone: organization design, security and governance controls, Terraform for all infrastructure, and CI/CD pipelines and deployments across all environments, so the customer's team can provision, ship changes and keep security consistent on its own`; `Led network and IaC readiness for migrations from design through cutover, and authored or co-authored the designs for the IaC lifecycle, SCPs, tag policies, IPAM, network automation and firewall rules`; `Automated account vending, network onboarding and deployments on Terraform Cloud with OIDC federation, so CI/CD pipelines run without long-lived AWS keys`; `Built the landing zone, network and security Terraform: Control Tower, SCPs, tag policies, Transit Gateway, Direct Connect, VPN, hybrid DNS, VPC IPAM and Network Firewall`. devops and platform add `plus account baselines with IAM Identity Center, AWS Backup and Systems Manager Patch Manager` to the last one; ai-tools and bigtech drop the last one to stay on 2 pages.

### Global financial services customer (Sep 2024 -- Oct 2025)

- Role: `DevOps Consultant, Global financial services customer`.
- One bullet (his resume of 2026-12-10; dates were Oct 2024 -- Aug 2025 before it): `Built reusable, tested Terraform modules (terraform test, PyTest) that give application teams self-service AWS services with governance guardrails in a multi-account landing zone, with preventive and detective security controls built in, and EventBridge-based cross-account automation. Delivered proofs of concept and knowledge transfer across landing zone, compliance, security and migration workstreams.`

### Financial market infrastructure customer (Aug 2025 -- Dec 2025)

- Role: `DevOps Consultant, Financial market infrastructure customer`.
- One bullet on every variant (his resume of 2026-12-10; the end month was Nov 2025 before it): `Refactored and extended legacy Terraform into cloud-native IaC patterns and ran secure-infrastructure knowledge transfer for the customer's engineers.`
- IMPORTANT: this engagement MUST appear in every variant that lists the other two (all 9 do); dropping it leaves a 6-month gap Aug 2025 to Feb 2026.

### Programs and recognition (generic wording only)

The Experience `Internal Impact` bullet (bigtech: the `Talks` and `Programs` lines in `talks.tex`) uses these exact strings. No internal program names, talk titles, event or challenge names, ranks or ticket IDs.

- `AWS Professional Services MLOps SME program graduate` (2025).
Since his resume of 2026-12-10 the bullet is a lead line plus 3 sub-bullets:
- Lead: `Built an internal AI architecture agent that draws AWS diagrams and writes design docs, decks, cost estimates and CloudFormation, now installed by 800+ AWS builders in 30+ countries`.
- `Authored 3 internal AWS Prescriptive Guidance items (2 patterns, 1 guide), co-authored 2 more, wrote an AWS Jam challenge and tested DevOps and GenAI Jam content (2026)`.
- `AWS technical field community ambassador (DevOps, CloudOps, AI/ML, Serverless, Agentic AI), graduate of 2 communities with Gold status, Anthropic Claude Ambassador, and mentor to 4 engineers in a Claude cohort (2026)`.
- `Reviewed 3 AWS workshops and 4 AWS Prescriptive Guidance items for other authors as a qualified security and content reviewer. Certified internal speaker (senior level), with tech talks on Terraform testing and GitOps (2026)`.
- Replaced: `Associate Speaker Certification (Renewed 2026)`, `Senior Speaker Certification (2026)`, `Security content review qualification (2026)`, `AWS Jam content tester, DevOps and GenAI (2026)`, and the old community order `(AI/ML, DevOps, CloudOps, Agentic AI, Serverless)`.
- `AWS Training and Certification subject matter expert contributor` and `AWS early-career technical program graduate` (2024): INFO.md only for now.
- `MLOps SME Program Graduate (Jun -- Aug 2025)` is the Experience label on every variant (his resume of 2026-12-10); general's body: `Completed an intensive AWS MLOps training and assessment program by building a SageMaker image-classification pipeline that trains, gates and deploys models with blue/green canary endpoints, auto-scaling and PSI drift detection, in Terraform and CodePipeline behind CloudFront, API Gateway and Lambda. Published as a solution under aws-samples (MIT-0).` Published as an aws-samples repo, so it stays.
- Unpublished or internal-only items stay off every surface until they have a public URL: draft or submitted guidance patterns, unpublished blogs, peer reviews, internal tools and projects, internal awards or rankings, utilization figures. Exception, his resume of 2026-12-10: the internal architecture agent with its install count, the guidance items he authored and co-authored, and his review counts, in the exact strings above. No AWS blog post by Sagar exists yet (AWS blog directory search, 2026-10-18).

## Published AWS samples (verified 2026-10-18 against each repo's main branch)

All three are listed in the `Publications & Recognition` section (bigtech: `Publications & Talks`, which still lists only the first two: its letter-size page 2 is full, and even a one-line third entry pushed it to 3 pages on 2026-10-19) as `Published solution: aws-samples/<repo> (author, MIT-0)` (general: a plain title, then `author, aws-samples/<repo>, MIT-0`). In sentences write `published as a solution under aws-samples`, never `published by AWS` (his ruling of 2026-10-25). Authorship: `xsagarx-aws` (commit author `Sagar Gupta`) is the only human committer on each (`gh api repos/aws-samples/<repo>/contributors`). Never quote their star counts (4 each on the first two; aws-samples has 9,000+ public repos). The Experience MLOps bullet keeps the first sample's link; the other two are only referenced in the Internal Impact bullet (`see Publications`), so none is listed twice in full.

**aws-samples/sample-sagemaker-image-classification-mlops** (main at `c124044`):

- Size: `86 Terraform files across 4 stacks and 13 reusable modules` (`git ls-files '*.tf' | wc -l`, `ls -d modules/*/`). Never `89 files` or `14 modules`: those were the first release, before PR #4 removed the SageMaker Model Monitor module.
- Drift: `PSI drift detection` on the endpoint's output scores (`scripts/drift/compute_drift.py`), hourly. Never `Model Monitor`. A drift or fairness alarm **starts retraining**; it does not roll back.
- Rollback: blue/green canary (10% of the new fleet's capacity by default; `LINEAR` and `ALL_AT_ONCE` selectable) with auto-rollback on the endpoint **error and latency alarms**. Say `canary`, not `weighted traffic shifting`.
- Gates: clinical quality gate (accuracy >= 0.85, recall >= 0.95, precision >= 0.80, AUC >= 0.90) plus a Fairlearn fairness gate; every model registers as `PendingManualApproval`.
- Explanations: Grad-CAM and sampled **region Shapley** values. Not the SHAP library.
- A2I human review is **optional** and off by default (`enable_human_review = false`).
- Stack: TensorFlow/Keras training jobs (VGG16, DenseNet121, EfficientNetV2M ensemble), a TensorFlow Serving endpoint, a plain Python Lambda behind API Gateway, a static HTML/JS web UI on CloudFront. There is **no FastAPI and no React** in the repo.
- Do not claim a model was trained and shipped: the README's September 2026 BreakHis run failed the gates (accuracy 0.76, recall 0.90) and registered nothing. Say the pipeline trains, gates and ships.
- Security: checkov 0 failed checks in CI (run 37437169016 on `c124044`), every skip documented.

**aws-samples/sample-aws-terraform-org-governance** (main at `1b063ab`, re-read 2026-12-21):

- Policy types: `six policy types` (SCP, RCP, tag, backup, AI services opt-out, chat applications) as 20 policy documents. Never `all six`: the AWS Organizations user guide lists 13 policy types (2 authorization, 11 declarative) as of 2026-10-18.
- Delegated admin: `14 services` (16 resources in `delegation.tf` at `1b063ab`, minus the Access Analyzer service-linked role and the Macie management-account enablement). Never `15 services`: that was `c4e0b38`.
- OU tree up to 5 levels, Control Tower baselines parent before child, a 513-entry Control Tower control ID map.

**aws-samples/sample-agentcore-harness-agent-terraform** (main at `bb65454`, published 2026-10-19):

- A skills-based AWS architecture agent hosted on the Amazon Bedrock AgentCore harness, deployed entirely with Terraform: `71 resources in 12 .tf files` (`git ls-files '*.tf'`, count of `resource "` blocks).
- `9 MCP tools`: the 8 in `tool_names` (`hosted/terraform/variables.tf`) plus `ask_architect`, on AgentCore Runtime behind AgentCore Gateway. The gateway's Cedar policy is default-deny and permits only the listed tools and caller roles.
- `3 agent skills` (`skills/`: aws-archify, aws-design-doc, aws-docs-lookup). Served to Claude Code, Codex and Kiro.
- AgentCore Memory and AgentCore Evaluations; `promote.sh` moves a version to the pinned `PROD` endpoint only after it passes an evaluation.
- Operations: CloudWatch alarms, a CloudWatch Synthetics canary and an AWS Budgets budget.

## Earlier roles

- `Professional Services - Intern`, AWS, Mar 2024 -- Jul 2024.
- `Software Developer - Intern`, Ikarus-3D, May 2023 -- Jul 2023.

Titles changed 2026-11-17 on Sagar's ask, to match the portfolio's Experience cards (it was `Associate Professional Services -- DevOps (Internship)` and `Software Developer Associate (Internship)`).

## Education

- MCA, NIT Warangal: `Sep 2021 -- Jul 2024`. CGPA 8.38. NIMCET AIR 208. First Division with Distinction. (INFO.md is authoritative -- current resume `Aug 2021 -- Jun 2024` is off by one month on both ends.)
- BCA, DAVV Indore: `May 2018 -- Aug 2021`. CGPA 7.34. (Current resume `Jun 2018 -- Jun 2021` is wrong on both ends.)

## Certifications (5 industry)

Ordered by relevance to primary target role (Cloud/DevOps/MLOps). Match badge IDs from Credly.

| # | Name | Issued | Expires |
|---|---|---|---|
| 1 | AWS Certified Solutions Architect -- Associate | Jul 2024 | Jul 2027 |
| 2 | AWS Certified Developer -- Associate | Jan 2026 | Jan 2029 |
| 3 | AWS Certified Machine Learning Engineer -- Associate | Jun 2025 | Jun 2028 |
| 4 | AWS Certified AI Practitioner | Jul 2025 | Jul 2028 |
| 5 | AWS Certified Cloud Practitioner | May 2024 | Jan 2029 |

Expired: HashiCorp Certified: Terraform Associate (003), issued Sep 2024, expired 2026-09-10. It is off every variant. Canonical claim is `5x AWS certified`; never `6x` or `AWS/HashiCorp certified`.

Note (corrected 2026-10-18): Credly's `badges.json` shows Cloud Practitioner expiring `2029-01-31`. Passing Developer Associate on 2026-01-31 renewed it, so the portfolio JSON value was right and the old `2027-05-02` note here was stale.

Also on Credly (not an AWS cert, so the count stays `5x AWS certified`): `Claude Partner Badge - Claude Code`, issuer Anthropic, issued 2026-09-23, expires 2027-03-23, public, badge https://www.credly.com/badges/5e4ea6eb-b781-4c83-a0f1-231e2b92e777 (re-checked 2026-10-18 via `https://www.credly.com/users/sagar-gupta.f8eb96cc/badges.json`; the profile handle is `sagar-gupta.f8eb96cc`, `sagar-gupta.6c9fd6e2` returns "Resource not found"). On `ai-tools` only since 2026-10-18, as `Anthropic badge: Claude Partner Badge - Claude Code (Sep 2026)` on the certifications line; the heading stays `Industry Certifications (5)`.

Optional resume additions from learning badges: `Well-Architected Proficient (Jan 2026)`, `AWS AI-DLC Ambassador L100 (Jun 2026)`. Both are current and role-relevant.

## Open source (RECONCILED, verified 2026-10-10, re-checked 2026-11-17 and 2026-12-21)

**Merged (14 PRs, 12 repos):**
1. Apache Airflow #63109 -- 2026-03-23 -- template_fields on SalesforceBulkOperator.
2. PrefectHQ/prefect #20956 -- 2026-03-04 -- deployment-steps-as-Python doc.
3. feast-dev/feast #6081 -- 2026-03-16 -- Claude Code agent skills for Feast.
4. awslabs/mcp #2607 -- 2026-03-09 -- Kendra docs menu fix.
5. cloudposse/terraform-aws-tfstate-backend #197 -- 2026-03-24 -- S3 native locking docs.
6. awslabs/agent-plugins #132 -- 2026-04-30 -- defusedxml extension guard.
7. awslabs/agent-plugins #212 -- 2026-07-08 -- quote CLAUDE_PLUGIN_ROOT in hook commands.
8. lucide-icons/lucide #4512 -- 2026-07-09 -- Vue Icon kebab-case icon-node prop.
9. axios/axios #11059 -- 2026-07-13 -- AxiosError message from AggregateError.errors.
10. expressjs/multer #1426 -- 2026-08-29 -- files skipped by fileFilter no longer consume maxCount.
11. terraform-aws-modules/terraform-aws-atlantis #446 -- 2026-10-08 -- pass service.security_group_egress_rules through to the ECS service security group.
12. PrefectHQ/prefect #23557 -- 2026-10-24 -- allow the provisioned ECS execution role to create CloudWatch log groups.
13. terraform-aws-modules/terraform-aws-s3-bucket #416 -- 2026-11-16 -- avoid null filter attribute lookups on Terraform versions before 1.12.
14. terraform-aws-modules/terraform-aws-dynamodb-table #117 -- 2026-11-25 -- replace deprecated hash_key/range_key with key_schema blocks.

**Co-authored (not counted in the 14):** aws-ia/terraform-aws-vpc #184 -- root-caused the Cloud WAN attachment-replacement bug; fix co-authored into v4.8.0.

**Open:**
- hashicorp/terraform-provider-aws #46867 -- IoT CloudWatch metric substitution validation.

**Closed unmerged (do NOT list):** aws-cdk #37601, mcp/python-sdk #2446, chroma #6590, dspy #9405.

Canonical resume claim: `14 upstream PRs merged` (since 2026-12-21, from the GitHub search API; it was 13 until dynamodb-table #117, which his 2026-12-10 resume did not count yet, and 11 before Prefect #23557 and s3-bucket #416), with a list like `axios, Apache Airflow, lucide, Prefect, Feast, awslabs/mcp, multer, and others`. Do not quote an open-PR count. Never `7 upstream PRs`, `6 merged`, `11 merged` or `13 merged`; all are stale.

**Resume section shape (2026-10-18, count updated 2026-12-21):** header `Open Source Contributions (14 merged upstream)`, then the top 5 behavior fixes with one impact line each, then one `Also merged` line: Prefect (#20956, #23557), Feast, awslabs/agent-plugins (#132, #212), awslabs/mcp, cloudposse tfstate-backend, terraform-aws-modules (s3-bucket #416, dynamodb-table #117), and `Co-authored the aws-ia/terraform-aws-vpc v4.8.0 fix.` Top 5 order: axios, Airflow, lucide, multer, atlantis (devops, cloud and platform lead with atlantis; mlops and aiml lead with Airflow). Prefect, Feast, awslabs/mcp and cloudposse are docs or skill-file PRs, so they stay in the comma line. The open terraform-provider-aws #46867 is off every variant.

- Star counts (live 2026-12-21): axios 109K, Airflow 48K, lucide 26K, multer 12K; (live 2026-10-18) Prefect 24K, awslabs/mcp 9.8K, Feast 7.3K (never `9K`), atlantis 557.
- agent-plugins #132 only moves the defusedxml dependency check after the file-extension check, ending a spurious warning on every Edit/Write. It is **not** a security or XXE fix; never `guard` or `XXE`.
- Linked issues: axios closes #6721; lucide closes #3485 (a TypeError crash); multer fixes #1419; atlantis closes #444 (v5 replaced custom egress rules with a hardcoded allow-all).

## Coding profiles (RECONCILED)

- LeetCode (verified 2026-10-10): `Guardian badge, 2166 peak rating (current equals peak; LeetCode shows the API's 2165.70 rounded, so never 2165), 1300+ problems (1328 live on 2026-10-18), 107 contests, top 1.1% of contestants`. Never `Knight`, `2007`, `1200+` or `100+ contests`; all stale. **NEVER 2000+ on LeetCode alone.**
- GeeksforGeeks: `500+ DSA problems` (521 live, 2026-10-10). Never `400+`.
- HackerRank: `6-Star Problem Solving, 5-Star C++`.
- Combined phrasing (only if using it): `1800+ problems across LeetCode + GfG` (1324 + 521; do NOT say 2000+ unless HackerRank problem count is added and verified). Preferred: quote per-platform, no aggregate.
- Portfolio `personal.json.statistics.coding_questions: 2000+` and `about.competitive_programming: "2000+ problems solved across platforms"` -- reduce to `1800+ problems across LeetCode and GeeksforGeeks` OR quote per-platform.

## Competitions

- `Rank 1289 -- Google Kick Start Round E '22` (Sep 2022). Never `Top 5%`: the certificate shows the rank only and the round's participant count is not on record (re-checked 2026-10-18). On `sde` and `bigtech` only since 2026-10-18. Certificate link: `https://github.com/Sagargupta16/Sagargupta16/blob/main/certificates/google_kickstart_2022-09.pdf` (the old `Certificates/Google-KickStart-September-2022.pdf` path returns 404).
- `Rank 1699 -- Google Kick Start Round B '22` (May 2022) -- drop from resume, keep on portfolio.
- College fest results (1st Coding Cauldron '23 and QFiesta IGNOSI '22; 2nd Manage the Damage '23 and Trial By Code IGNOSI '22; 3rd Logic Head '22 and MOTHRA '21; 4th TriNIT Hackathon): **off every variant since 2026-10-18**, kept on the portfolio. At 2 years into an AWS role they read as dated detail next to AWS-published samples and merged upstream fixes.
- NIMCET AIR 208 and CGPA live on the Education line only, not in a separate section.

## Featured projects (7+/10 bar)

Ranked by role fit and recency. Each variant may re-rank. All descriptions ~one line + tech stack + link. Re-measured 2026-10-18 against each repo's README and CHANGELOG on main; Ledger Sync and orrery re-measured 2026-10-19.

Since 2026-10-19 every variant leads Projects with Ledger Sync, then orrery (ai-tools: orrery, then Ledger Sync), then the 3 entries that fit the variant best, 5 featured in total.

1. **Ledger Sync** (Jan 2026) -- Self-hosted personal-finance app. React 19, TypeScript, FastAPI, SQLAlchemy 2; SQLite in development, **Neon PostgreSQL 17 in production**; FastAPI on **Vercel** (ASGI), React on GitHub Pages. 31 protected pages (the router also has 3 public routes; re-read 2026-12-22, never 23 or 26); `.xlsx/.xls/.csv` imports with SHA-256 transaction IDs (idempotent re-imports); AI assistant with 19 read-only tools (README: `Nineteen read-only, user-scoped financial tools`, re-read 2026-12-22). `320+ test files` across both stacks (326 on 2026-12-22, `test_*.py` plus `*.test.ts(x)` on main, `gh api .../git/trees/main?recursive=1`, 2026-10-19). Repo created 2026-01-09; live URL returned 200 on 2026-10-19. Never `CSV/OFX`, `fuzzy-match dedup`, or `SQLite` as the production database. https://sagargupta.online/ledger-sync/
2. **orrery** (Oct 2026) -- Agent Skill and Claude Code plugin: YAML spec to animated architecture diagrams. Node.js, ELK layout, SVG. `18,600+ icons` (README on 2026-12-22: 18,673; not all are vendor icons, so never `official`), 4 reviewer agents and 77 reference diagrams on the same day. Earlier count: 18,300 (orrery README, re-checked 2026-11-17 at v0.12.2: AWS 810, Azure 636, Google Cloud 233, Kubernetes 40, GitHub Octicons 408, IBM Carbon 2,783, plus 5,558 tech logos, 6,305 neutral symbols and Phosphor 1,527; it was 18,209 on 2026-10-18); cloud packs rebuilt from each vendor's own download, pinned by checksum. A validator whose every finding names the fix; a review board of 3 read-only reviewer agents (conventions, flow, legibility); `40 reference diagrams` rendered from specs and checked against the renderer by CI. Runs in Claude Code, Codex, Cursor, Gemini CLI and Kiro (Agent Skills). Latest release v0.7.0 (2026-10-18); repo created 2026-10-11; https://sagargupta.online/orrery/ and the gallery returned 200 on 2026-10-19. https://sagargupta.online/orrery/
3. **Claude Cost Optimizer** (Mar 2026) -- Claude Code plugin, MCP cost server (`mcp-cost-server`), CLI grader (`claude-rate`) and web calculator. Cache-aware billing corrected a modelled 30-turn Opus 5.5 session from `$3.44 to $0.74` (CHANGELOG); golden-value tests in all three implementations (27 vitest, 13 unittest, 5 node:test). 38 stars, the most of any own repo. **Never `30-60%`**: the README says no typical saving has been published, so the repo quotes none (its GitHub description still says `Save 30-60%` and needs fixing). https://sagargupta.online/claude-cost-optimizer/
4. **LeetCode Rating Predictor** (Dec 2023) -- Python/TensorFlow/NumPy/FastAPI/React. 15 engineered features. Fixed a participant-count train/serve skew that had tripled backtest error: `MAE 38.76 to 12.46 on 57 contests`. NumPy-only serving, runtime `~1.8 GB to ~65 MB`, pinned by a golden test. Weekly data refresh re-runs the backtest. **Never `MAE ~7.8` or `121K+ records` as the headline**: the README retired the 7.84 figure because it came from a random record split that leaks users. Current numbers if needed: held-out users MAE 14.14; recent-contest backtest MAE 9.11 and 7.58 on two 50-user samples (model 2.4.0). https://leetcode-rating-predictor.onrender.com/
5. **Zero-Downtime Deploys** (Jul 2025, named Blue-Green AWS Terraform until 2026-12-30) -- 15 Terraform modules (plus bootstrap and tests), ECS on an EC2 Auto Scaling Group, NOT Fargate. CodeDeploy `TimeBasedCanary` 30% for 1 minute with rollback on a 5xx spike or unhealthy target; 80% coverage gate in CodeBuild; 8 `.tftest.hcl` files with `tests/mocks/aws.tfmock.hcl`; Checkov and tflint in CI. Never `18 modules` (the GitHub description still says 18).
6. **Bedrock Multi-Model MCP** (Apr 2026) -- 38 text models from 11 providers (README, 2026-12-22), 3 image, 1 video, 5 embedding models, 8 tools. Benchmark 2026-10-18 in us-east-1: the 26 text models of that day all answered, 156 of 156 calls succeeded. **Never `500+ models`.** Not on npm.
7. **itr-agent** (Jul 2026) -- Local-first MCP server for Indian income tax: 12 tools + a `file_my_itr` prompt; the LLM never does arithmetic, a deterministic engine over a versioned JSON rule pack computes every number. 280 tests (README, 2026-12-22); CI matrix ubuntu + windows x Node 22/24/26 (green on main 2026-10-18). npm still serves 0.3.0 (the v0.5.1 publish failed), so never claim an npm or MCP registry listing or users.
8. **skillcheck** (Jul 2026) -- Agent Skills conformance linter: 36 rules with skills-ref parity, SARIF 2.1.0, GitHub Marketplace action. `284 npm downloads in the last month` (api.npmjs.org, 2026-09-17 to 2026-10-16; re-measure before reuse). Do not claim runtime trigger tests or a compatibility matrix (the repo description promises them; they do not exist yet).
9. **Kinfolk** (Jul 2026) -- Collaborative family graph (a DAG, consent links between owners). Next.js 16, React 19, Drizzle on Neon. Live: https://kinfolk-neon.vercel.app/ (`/api/health` returned `ready`, v0.5.0, 2026-10-18). Featured on sde and bigtech only.
10. **GitScope** (Mar 2026) -- Chrome extension for GitHub profile insights. JS/Manifest V3/GitHub GraphQL/Cloudflare Workers. https://chromewebstore.google.com/detail/gitscope/fndaanihifimmlnmkjdmjbbkbdajolff
11. **Instagram Likes Leaderboard** (Feb 2026) -- TypeScript/Preact/Browser API. `Other Notable Projects` line. A browser-console tool (README), never `browser extension`.
12. **Claude Skills Marketplace** -- Claude Code plugin marketplace, 16 plugins (not 25). Every plugin ships a skill; only dev-workflow, git-advanced and oss-contrib also have commands, agents and hooks, so never `each with slash commands, agents, and hooks`.

Off every variant (re-checked 2026-10-18): **StockSage AI** (the README says it is a Phase 1 scaffold with empty placeholder files; `lstm_model.py` is 0 bytes, so never claim an LSTM forecaster). **Container Pipeline** (repo `container-pipeline`, farm-stack-aws-ecs until 2026-12-30) has no Terraform (0 `.tf` files); describe it only as `Docker + GitHub Actions OIDC deploy to ECR/ECS`. **Instagram Autopilot** posts animated SVG Reels; Bedrock writes the topic and caption text only, so never `Bedrock image and video generation`.

SageMaker skills rows say `Custom PSI drift jobs`, never `Model Monitor` (see the MLOps sample section). HackerRank is written `6-Star` on every variant.
13. **SelfHub** (Mar 2025) -- MCP server + MongoDB.

Placemento lives at https://github.com/MCA-NITW/placemento (live: placemento.onrender.com); the old `Sagargupta16/Placemento-...` URL is a 404. It is off every variant for now; whether sde lists it again is Sagar's call. Code Arena's live demo is frontend-only; describe it as a frontend.

General picks (2026-10-19): Ledger Sync, orrery, Claude Cost Optimizer, LeetCode Rating Predictor, Zero-Downtime Deploys; Other line: Bedrock Multi-Model MCP, itr-agent, skillcheck, GitScope, Kinfolk.

## Section-order canon (all 9 variants uniform, homogenized in commit 953843c)

`Summary -> Experience -> Publications & Recognition -> Certifications -> Projects -> Open Source -> Education -> Skills` (reordered 2026-10-18: Publications moved up next to Experience, Education moved below Projects and Open Source). `Publications & Recognition` is `achievements.tex`: the two aws-samples repos plus one LeetCode line (sde adds Kick Start). Bigtech puts `Publications & Talks` (`talks.tex`: the two samples plus one `Talks` and one `Programs` line in generic wording) in the slot after Experience via `\variantPublications`, and its `achievements.tex` (`Competitive Programming`) goes last, after Skills, via `\variantExtraSections`. Renamed from `Achievements` on 2026-10-18.

## Banned phrases (voice principles, non-negotiable)

`leverage`, `synergy`, `empower`, `unlock`, `velocity` (as noun without metric), `unblocking`, `compressing manual review cycles`, `AI-driven` (without measured deliverable), `end-to-end` (cap at ONE use per PDF), `significantly`, `world-class`, `cutting-edge`, `robust`, `seamless`. Every bullet: `action verb + measurable outcome + technology`. If a number is not available, drop the phrase.

## Paper size

- Global: A4 (as per CLAUDE.md).
- Exception: `bigtech` variant uses `letterpaper` (FAANG US-recruiter default).
