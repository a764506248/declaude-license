# Declaude Project License 1.0

[Read the license](LICENSE) · [Adoption kit](#adoption-kit) · [中文说明](#中文说明) · [Declaude](https://declaude.binorytools.com/#developer-roadmap)

A source-available license template for maintainers who want Claude, Claude Code and other Anthropic tools excluded from work on a specific project. It covers the people doing the work, the tools they use and the routes their data can take.

**Publication does not apply this license to any project.** The rights holder must identify an eligible release and set up affirmative acceptance. This template has not been reviewed by counsel. Obtain advice for your jurisdiction before adopting it.

## What changes in practice?

| Situation | Result under DPL 1.0 |
| --- | --- |
| An IDE silently falls back to Claude | Disable unverified routes. If a transfer occurred, follow §7. |
| A contractor uses Claude Code with a different model | Prohibited. The client itself is covered. |
| A maintainer asks Claude to plan a feature without sharing code | Prohibited for the covered project. |
| A team uses a verified non-Anthropic model | Allowed if delegated processing and fallback also pass the checks. |
| A developer works on an unrelated project | Outside the scope of this license. |

## Before adopting

- **Release control** — Verify contributions and model routes. Require a dated, signed approval before each release or deployment, including solo projects.
- **Evidence** — Retain minimal records for 24 months, subject to law. Respond to a specific evidence-based concern within five business days. Keep prompts, customer data and secrets out of these records.
- **Incidents** — Isolate the affected work immediately. Give private notice within 24 hours and follow up within seven calendar days. Rebuild affected work independently before reuse. Intentional violations can terminate permission immediately.
- **Scope** — This is a custom source-available license. Its exclusions conflict with [the Open Source Definition, §§5–6](https://opensource.org/osd). It does not override prior grants, statutory exceptions or [GitHub platform rights](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#5-license-grant-to-other-users). A public fork, pledge or badge does not establish contractual assent.

## Comparison and credits

Two earlier projects inform the comparison. [MITNC §(c)](https://github.com/the-shop/mitnc/blob/main/LICENSE#L55-L64) leaves independent developers their choice of tools. DPL restricts the entire covered workflow. [NA-STRICT-1.0](https://github.com/48ytw4q7zg-sudo/all_license_na/blob/main/NA-STRICT-1.0-ADDENDUM.md) already addresses project workflows and routing. DPL adds a signed release check, a fixed evidence period and short incident deadlines. NA-STRICT reaches some minority investors that DPL does not exclude on ownership alone.

DPL is an independent template. None of the referenced projects or companies is presented as a sponsor. The local identifier `LicenseRef-Declaude-1.0` is a custom reference.

## Using this template

You may reproduce and distribute the unchanged DPL 1.0 text and copy and fill in the adoption forms to offer it for your projects. Keep the version and title with the text. This permission concerns the template documents only. No project code is included in this repository.

## Adoption kit

Use these forms only after confirming authority to license the specified release. Check dependencies, third-party notices, contributor permissions and prior grants. If you cannot verify ownership or support affirmative acceptance, pause adoption. Consult local counsel about enforceability, privacy, notice and mandatory law.

### 1. Release Schedule

Publish the completed schedule beside the [unchanged DPL 1.0 text](LICENSE). Replace each bracketed field. Identify a fixed artifact or source snapshot separately from the schedule to avoid a self-referential commit ID.

| Field | Complete before release |
| --- | --- |
| Licensor and copyright notice | [Rights holder, year and notice] |
| Project and release | [Name, version, fixed source revision or artifact digest] |
| Effective date | [Date and time in UTC] |
| Included materials | [Paths or versioned manifest] |
| Exclusions | [Dependencies, third-party files, user content and other exceptions] |
| Terms | [Permanent link to included DPL 1.0 and this schedule] |
| Acceptance process | [Working URL or documented signature process] |
| Private notices | [Monitored contact for incidents and requests] |

Describe any additional agreements separately. Preserve rights in excluded files. Give each distributed copy the full notices, terms, schedule, modification record and acceptance instructions. Link the documents in the hosted interface as well.

### 2. Acceptance example

Show the terms and schedule before an affirmative action. Make them downloadable. Do not preselect the checkbox. Offer an opportunity to request clarification and to decline. Record the accepted documents, version, identity, authority and timestamp privately, subject to applicable law. A public repository alone does not implement this process.

> I have read and accept DPL 1.0 and the attached Release Schedule for [project, release, revision] on behalf of [recipient]. I am authorized to accept. I understand the exclusion of Anthropic tools across this project, the release checks, 24-month record requirement, 24-hour incident deadline and potential loss of permission.
>
> [Authorized signature or authenticated confirmation] · [UTC date and time]

### 3. Release approval

Block publication or deployment until all applicable checks pass. Use an authenticated approval, including for a solo release. Keep the record private.

- [ ] Identify revision, schedule, acceptance record and review date.
- [ ] Verify contribution origins, contractor commitments and redistribution rights.
- [ ] Record allowed providers, clients and models, or explicitly record none.
- [ ] Verify indexing, subagents, automatic fallback, runtime and other routes. Disable unknown routes.
- [ ] Check crawler exclusions and access controls where applicable. Document platform limits.
- [ ] Isolate suspect work and resolve open incidents affecting this release.

> I reviewed [revision] against DPL 1.0. All applicable checks passed. The approved routes and reasons for any inapplicable checks are recorded in [private reference].
>
> [Reviewer role and signature] · [UTC date and time]

### 4. Incident report

Stop and isolate first. Use the private contact in the schedule within 24 hours of awareness. Do not post incident details in a public issue.

> Affected revision [identifier]. First known at [UTC]. Exposure window [range]. Provider and route [description]. Likely scope [categories]. Containment [actions]. Follow-up due [UTC, within seven calendar days of awareness].

Report deletion requests separately from verified deletions, unresolved copies, independent rebuilds and new checks. Keep secrets, customer data, raw prompts and source out of the report. Review §§7–8 before resuming any affected workflow.

## 中文说明

[英文条款原文](LICENSE) · [采用表格与签署示例](#adoption-kit) · [Declaude 讨论区](https://declaude.binorytools.com/#developer-roadmap)

这份协议供希望在特定项目中排除 Claude、Claude Code 及其他 Anthropic 工具的开发者使用。它允许符合条件的接受者商用、修改、分发和销售受许可的材料。本文为中文导读，具体以英文条款和项目发布清单为准。模板尚未经律师审查。

### 限制覆盖哪些场景

- **授权对象**　协议不给 Anthropic、其控制范围内的企业及代表其执行相关任务的代理人授予权利。不得专门为其提供受保护的项目材料。
- **开发过程**　接受协议后，即使不发送源码，也不能用 Claude 为该项目做规划、评审或测试。用 Claude Code 调用其他模型同样受限。独立且无关的项目不在范围内。
- **间接处理**　第三方平台、代理、自动回退、后台索引和委托处理都要核实。无法查明的通道保持关闭。临时处理、零留存也不例外。
- **发布与留档**　每次发布或部署前须由负责人签字确认，个人开发者可自行审核签字。合规记录原则上保存 24 个月。收到有具体证据的书面质疑后，五个工作日内提交适当脱敏的说明。无需交出设备、私有仓库、提示词或密钥。
- **出现问题**　立即暂停相关流程并隔离受影响内容。原则上在知悉后 24 小时内私下通知授权方，七个自然日内跟进。独立重做受影响内容并复核后才能恢复。故意违规、绕过限制或伪造记录可能立即导致授权终止，恢复须取得书面同意。

### 怎样采用

权利人可复制完整英文协议，填写[发布清单](#1-release-schedule)，指定版本与受保护的文件，排除无权重新授权的内容，并提供明确的接受入口和私下通知渠道。先核对贡献者授权、第三方依赖、已有版本许可和当地法律。请在签署前突出提示限制、记录、通知及终止条款，并让接受者保存全文。

本仓库只发布模板，不会自动变更任何项目的授权。访问、点星、在 GitHub 上派生仓库或签署公开倡议都不能代替本协议要求的明确接受。协议保留[平台授予的权利](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#5-license-grant-to-other-users)和法定例外。由于限制使用对象和用途，请按源码可见许可证介绍，避免标注为符合 [OSI 定义](https://opensource.org/osd)的开源协议。

与 [MITNC](https://github.com/the-shop/mitnc) 和 [NA-STRICT](https://github.com/48ytw4q7zg-sudo/all_license_na/blob/main/NA-STRICT-1.0-ADDENDUM.md) 的区别见[英文对照说明](#comparison-and-credits)。DPL 强化了发布把关和事件响应，对单纯少数持股的排除范围则比 NA-STRICT 窄。
