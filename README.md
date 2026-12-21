# Declaude Project License 1.1

[Read the license](LICENSE) · [Adoption kit](#adoption-kit) · [中文说明](#中文说明) · [Declaude](https://declaude.binorytools.com/#developer-roadmap)

A source-available license template for maintainers who want Claude, Claude Code and other Anthropic tools excluded from work on a specific project. It covers the people doing the work, the tools they use and the routes their data can take.

**Publication does not apply this license to any project.** The rights holder must identify an eligible release and set up affirmative acceptance. This template has not been reviewed by counsel. Obtain advice for your jurisdiction before adopting it.

## What changed in 1.1?

- **Who may receive the work** (§§1–2). The default test covers control and acting for Anthropic. A rights holder can select **Extended ownership** in the Release Schedule to exclude beneficial stakes in either direction, however small. Check the exception for passive pooled investments before selecting it.
- **Processing and results** (§§2–3). The terms cover crawler copies, retrieval, training, evaluation and project work routed through another provider. A prohibited task remains covered if someone passes on only its results.
- **Redistribution** (§4). Include the identifier, notices, schedule and available provenance with covered material in packages, datasets and model artifacts. A hosted service should show the version and link to the terms and schedule.
- **Unexpected routes** (§§5–7). Investigate the actual route. Stop affected distributions, isolate suspect work and follow the incident deadlines even when a vendor hid the route.

Existing releases follow their accepted terms. [Read DPL 1.0](https://github.com/a764506248/declaude-license/blob/v1.0.0/DPL-1.0.md).

## What changes in practice?

| Situation | Result under DPL 1.1 |
| --- | --- |
| An IDE silently falls back to Claude | Disable unverified routes. If a transfer occurred, follow §7. |
| A contractor uses Claude Code with a different model | Prohibited. The client itself is covered. |
| A maintainer asks Claude to plan a feature without sharing code | Prohibited for the covered project. |
| A team uses a verified non-Anthropic model | Allowed if delegated processing and fallback also pass the checks. |
| A search engine links to an authorized copy | A search result alone does not establish prohibited processing. |
| A mirror supplies an identifiable copy known to come from prohibited processing | Stop using that copy. Obtain an independent lawful copy and follow §7 where applicable. |
| A holder owns a small noncontrolling stake in Anthropic and acts independently | Excluded if the schedule selects Extended ownership, subject to the pooled-fund exception. |
| A developer works on an unrelated project | Outside the scope of this license. |

## Before adopting

- **Release control** — Verify contributions and model routes. Require a dated, signed approval before each release or deployment, including solo projects.
- **Evidence** — Retain minimal records for 24 months, subject to law. Respond to a specific evidence-based concern within five business days. Keep prompts, customer data and secrets out of these records.
- **Incidents** — Isolate the affected work immediately. Give private notice within 24 hours and follow up within seven calendar days. Rebuild affected work independently before reuse. Intentional violations can terminate permission immediately.
- **Scope** — This is a custom source-available license. Its exclusions conflict with [the Open Source Definition, §§5–6](https://opensource.org/osd). It does not override prior grants, statutory exceptions or [GitHub platform rights](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#5-license-grant-to-other-users). A public fork, pledge or badge does not establish contractual assent.

## Comparison and credits

The Shop’s [MITNC-1.0](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE) inspired DPL’s limits on supplying material to Anthropic, reservations for mining and downstream notices. Qxw’s [NA-STRICT-1.0](https://github.com/48ytw4q7zg-sudo/all_license_na/blob/e2e2b02dac14d341f3eb307e6e9e0926f8bc0c92/NA-STRICT-1.0-ADDENDUM.md) informed the project-wide tool rules, optional ownership test, treatment of intermediaries and incident procedures.

| Decision | DPL 1.1 rule |
| --- | --- |
| Independent use of Claude | DPL follows the stricter project-wide approach. MITNC §2(c) leaves tool choice to independent users. |
| Ownership | NA-STRICT includes minority interests by default. DPL requires an explicit schedule selection for that broader test. |
| Redistribution | DPL grants each eligible recipient direct rights after acceptance. MITNC permits sublicensing within its limits. |
| Verification | DPL retains its five-business-day response period. NA-STRICT provides 15 calendar days. |
| Termination | DPL §8 governs. Deliberate breaches listed there end permission immediately. Other material breaches have a seven-day cure process. Reinstatement requires written approval. MITNC’s 30-day reinstatement rule does not apply. |

DPL is an independent template. None of the referenced projects or companies is presented as a sponsor. The local identifier `LicenseRef-Declaude-1.1` is a custom reference.

## Crawler and mining notices

For online publication, pair the reservation in §2 with appropriate machine-readable notices on resources you control. Review [Article 4 of Directive (EU) 2019/790](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX%3A32019L0790) and the rules that apply where you publish. Keep any notice consistent with the uses reserved by the rights holder.

[Robots rules](https://www.rfc-editor.org/rfc/rfc9309.html#section-1) communicate preferences to cooperating crawlers. Use access controls for private resources. Check the date and source of any network indicator and corroborate it with service records. A shared IP address or a user-agent string alone cannot establish who collected a page or whether it entered training. See [NA-STRICT Schedule A](https://github.com/48ytw4q7zg-sudo/all_license_na/blob/e2e2b02dac14d341f3eb307e6e9e0926f8bc0c92/NA-STRICT-1.0-ADDENDUM.md#9-machine-readable-reservations-and-technical-limits) for a dated example.

## Using this template

You may reproduce and distribute the unchanged DPL 1.1 text and copy and fill in the adoption forms to offer it for your projects. Keep the version and title with the text. This permission concerns the template documents only. No project code is included in this repository.

## Adoption kit

Use these forms only after confirming authority to license the specified release. Check dependencies, third-party notices, contributor permissions and prior grants. If you cannot verify ownership or support affirmative acceptance, pause adoption. Consult local counsel about enforceability, privacy, notice and mandatory law.

### 1. Release Schedule

Publish the completed schedule beside the [unchanged DPL 1.1 text](LICENSE). Replace each bracketed field. Identify a fixed artifact or source snapshot separately from the schedule to avoid a self-referential commit ID.

| Field | Complete before release |
| --- | --- |
| Licensor and copyright notice | [Rights holder, year and notice] |
| Project and release | [Name, version, fixed source revision or artifact digest] |
| Effective date | [Date and time in UTC] |
| Included materials | [Paths or versioned manifest] |
| Exclusions | [Dependencies, third-party files, user content and other exceptions] |
| Ownership test | [Standard control and agency, or expressly select “Extended ownership” under §1] |
| Terms | [Permanent link to included DPL 1.1 and this schedule] |
| Acceptance process | [Working URL or documented signature process] |
| Private notices | [Monitored contact for incidents and requests] |

Use the same ownership selection in the schedule, eligibility check and acceptance record. Check whether each third-party license allows additional conditions before including its material. List any separate written permissions under §3. Preserve rights in excluded files. Give each distributed copy the full notices, terms, schedule, modification record and acceptance instructions. Link the documents in the hosted interface as well.

### 2. Acceptance example

Show the terms and schedule before an affirmative action. Make them downloadable. Do not preselect the checkbox. Offer an opportunity to request clarification and to decline. Record the accepted documents, version, identity, authority and timestamp privately, subject to applicable law. A public repository alone does not implement this process.

> I have read and accept DPL 1.1 and the attached Release Schedule for [project, release, revision] on behalf of [recipient]. I am authorized to accept and confirm that [recipient] is eligible under the selected ownership test [selection]. I understand the exclusion of Anthropic tools across this project, the release checks, 24-month record requirement, 24-hour incident deadline and potential loss of permission.
>
> [Authorized signature or authenticated confirmation] · [UTC date and time]

### 3. Release approval

Block publication or deployment until all applicable checks pass. Use an authenticated approval, including for a solo release. Keep the record private.

- [ ] Identify revision, schedule, selected ownership test, acceptance record and review date.
- [ ] Verify contribution origins, contractor commitments and redistribution rights.
- [ ] Record allowed providers, clients and models, or explicitly record none.
- [ ] Verify indexing, subagents, automatic fallback, runtime and other routes. Disable unknown routes.
- [ ] Check crawler exclusions and access controls where applicable. Document platform limits.
- [ ] Isolate suspect work and resolve open incidents affecting this release.

> I reviewed [revision] against DPL 1.1. All applicable checks passed. The approved routes and reasons for any inapplicable checks are recorded in [private reference].
>
> [Reviewer role and signature] · [UTC date and time]

### 4. Incident report

Stop and isolate first. Use the private contact in the schedule within 24 hours of awareness. Do not post incident details in a public issue.

> Affected revision [identifier]. First known at [UTC]. Exposure window [range]. Provider and route [description]. Likely scope [categories]. Containment [actions]. Follow-up due [UTC, within seven calendar days of awareness].

Report deletion requests separately from verified deletions, unresolved copies, independent rebuilds and new checks. Keep secrets, customer data, raw prompts and source out of the report. Review §§7–8 before resuming any affected workflow.

## 中文说明

DPL 1.1 适用于权利人指定并由接受者明确接受的版本。已按 [DPL 1.0](https://github.com/a764506248/declaude-license/blob/v1.0.0/DPL-1.0.md) 授权的版本继续按原条款执行。

[英文条款原文](LICENSE) · [采用表格与签署示例](#adoption-kit) · [Declaude 讨论区](https://declaude.binorytools.com/#developer-roadmap)

这份协议供希望在特定项目中排除 Claude、Claude Code 及其他 Anthropic 工具的开发者使用。它允许符合条件的接受者商用、修改、分发和销售受许可的材料。本文为中文导读，具体以英文条款和项目发布清单为准。模板尚未经律师审查。

### 限制覆盖哪些场景

- **授权对象**　协议不给 Anthropic、其控制范围内的企业及代表其执行相关任务的代理人授予权利。不得专门为其提供受保护的项目材料。
- **可选持股限制**　默认按控制关系和代理行为判断。发布清单明确选择“Extended ownership”后，双向直接或间接持股、投票权益或利润权益均纳入排除范围，不设最低比例。符合第 1 条条件的被动分散基金投资可豁免。
- **抓取与训练**　针对受限用途保留文本与数据挖掘权利，覆盖抓取、缓存、向量检索、预训练、微调、蒸馏、评测和合成数据生成。发布在线材料时应配套机器可读声明。单凭 IP 或浏览器标识无法认定访问者身份或证明训练行为。
- **开发过程**　接受协议后，即使不发送源码，也不能用 Claude 为该项目做规划、评审或测试。用 Claude Code 调用其他模型同样受限。独立且无关的项目不在范围内。
- **间接处理**　第三方平台、代理、自动回退、后台索引和委托处理都要核实。无法查明的通道保持关闭。临时处理、零留存也不例外。
- **中间副本和成果**　明知镜像、缓存或索引中的特定副本来自违规处理时，应停止使用该副本。仅出现搜索结果并不足以认定违规。不得通过拆分、转译、换账号或只交付评测分数等方式规避限制。
- **再分发**　软件包、数据集、基准测试或模型权重中含有受保护材料时，须随附完整条款、许可标识、发布清单、修改记录、接受方式和可依法披露的来源资料。接收方须自行取得许可。托管服务应清楚显示版本并链接条款及清单。
- **发布与留档**　每次发布或部署前须由负责人签字确认，个人开发者可自行审核签字。合规记录原则上保存 24 个月。收到有具体证据的书面质疑后，五个工作日内提交适当脱敏的说明。无需交出设备、私有仓库、提示词或密钥。
- **出现问题**　即使是供应商隐瞒的路由，也要立即关闭相关通道、暂停受影响版本的分发并隔离内容。原则上在知悉后 24 小时内私下通知授权方，七个自然日内采取合理措施移除或替换受影响内容，并报告进展。独立重做受影响内容并复核后才能恢复。故意违规、绕过限制或伪造记录可能立即导致授权终止，恢复须取得书面同意。

### 怎样采用

权利人可复制完整英文协议，填写[发布清单](#1-release-schedule)，指定版本与受保护的文件，排除无权重新授权的内容，并提供明确的接受入口和私下通知渠道。先核对贡献者授权、第三方依赖、已有版本许可和当地法律。请在签署前突出提示限制、记录、通知及终止条款，并让接受者保存全文。

本仓库只发布模板，不会自动变更任何项目的授权。访问、点星、在 GitHub 上派生仓库或签署公开倡议都不能代替本协议要求的明确接受。协议保留[平台授予的权利](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#5-license-grant-to-other-users)和法定例外。由于限制使用对象和用途，请按源码可见许可证介绍，避免标注为符合 [OSI 定义](https://opensource.org/osd)的开源协议。

与 [MITNC](https://github.com/the-shop/mitnc) 和 [NA-STRICT](https://github.com/48ytw4q7zg-sudo/all_license_na/blob/main/NA-STRICT-1.0-ADDENDUM.md) 的区别见[英文对照说明](#comparison-and-credits)。DPL 沿用项目内的严格工具限制，持股排除由权利人在发布清单中选择，违约与恢复许可按第 8 条处理。
