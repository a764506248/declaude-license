# Declaude Project License 1.2

[Read the license](LICENSE) · [Adoption kit](#adoption-kit) · [中文说明](#中文说明) · [Declaude](https://declaude.binorytools.com/#developer-roadmap)

DPL is a source-available license template. Eligible recipients can build and sell products and services using the covered work. Every release excludes Anthropic and the ownership interests defined in §1. Claude, Claude Code and other Anthropic tools are prohibited across the covered project, including work delegated to others.

**Publication does not apply this license to any project.** The rights holder must identify an eligible release and set up affirmative acceptance. This template has not been reviewed by counsel. Obtain advice for your jurisdiction before adopting it.

## What changed in 1.2?

- **Eligibility** (§1). The ownership exclusion applies in both directions, with no minimum stake, even if the Release Schedule omits it. Section 1 sets out the narrow exception for passive exposure through diversified funds.
- **Commercial use** (§2). Eligible recipients may charge for copies or hosted services after acceptance. A sale gives the customer no right to sublicense the material.
- **Project tools** (§§3 and 5). Keep the material out of Anthropic tools. Also exclude those tools from project tasks that use no project material, such as planning a feature from a blank prompt.

Existing releases follow their accepted terms. [DPL 1.1](https://github.com/a764506248/declaude-license/blob/eb687ed6c7b26ab7bfef6b142f5b025cc7a32f2a/LICENSE) · [DPL 1.0](https://github.com/a764506248/declaude-license/blob/v1.0.0/DPL-1.0.md).

## What changes in practice?

| Situation | Result under DPL 1.2 |
| --- | --- |
| An eligible developer sells a modified package | Allowed after acceptance. Follow §4 and give recipients the complete terms and acceptance route. |
| An IDE silently falls back to Claude | Disable the route and follow §7, even if the call contained no project files. |
| An editor supports several models | Verify that direct calls, fallback and background processing all exclude Anthropic tools. |
| A contractor uses Claude Code with a different model | Prohibited. The client itself is covered. |
| A maintainer asks Claude to plan a feature without sharing code | Prohibited for the covered project. |
| A team uses a verified non-Anthropic model | Allowed if delegated processing and fallback also pass the checks. |
| A search engine links to an authorized copy | A search result alone does not establish prohibited processing. |
| A mirror supplies an identifiable copy known to come from prohibited processing | Stop using that copy. Obtain an independent lawful copy and follow §7 where applicable. |
| An independent holder owns 0.1% of Anthropic directly | Excluded under §1 even when the schedule says nothing about ownership. |
| A Group member holds 0.1% of the recipient company | That company is excluded under the same rule. |
| A person has exposure only through a diversified pooled fund | Eligible on this point if all three conditions in §1 are satisfied. |
| A developer works on an unrelated project | Outside the scope of this license. |

## Before adopting

- **Release control** — Verify contributions and model routes. Require a dated, signed approval before each release or deployment, including solo projects.
- **Evidence** — Retain minimal records for 24 months, subject to law. Respond to a specific evidence-based concern within five business days. Keep prompts, customer data and secrets out of these records.
- **Incidents** — Isolate the affected work immediately. Give private notice within 24 hours and follow up within seven calendar days. Rebuild affected work independently before reuse. Intentional violations can terminate permission immediately.
- **Scope** — This is a custom source-available license. Its exclusions conflict with [the Open Source Definition, §§5–6](https://opensource.org/osd). It does not override prior grants, statutory exceptions or [GitHub platform rights](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#5-license-grant-to-other-users). A public fork, pledge or badge does not establish contractual assent.

## Comparison and credits

The Shop’s [MITNC-1.0](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE) inspired DPL’s limits on supplying material to Anthropic, reservations for mining and downstream notices. Qxw’s [NA-STRICT-1.0](https://github.com/48ytw4q7zg-sudo/all_license_na/blob/e2e2b02dac14d341f3eb307e6e9e0926f8bc0c92/NA-STRICT-1.0-ADDENDUM.md) informed the project-wide tool rules, ownership exclusion, treatment of intermediaries and incident procedures.

| Decision | DPL 1.2 rule |
| --- | --- |
| Independent use of Claude | MITNC §2(c) leaves tool choice to independent users. DPL §3 applies the project-wide ban to independent users too. |
| Ownership | DPL follows NA-STRICT’s two-way ownership exclusion, including minority interests and the narrow pooled-fund exception. |
| Redistribution | DPL grants each eligible recipient direct rights after acceptance. MITNC permits sublicensing within its limits. |
| Verification | DPL retains its five-business-day response period. NA-STRICT provides 15 calendar days. |
| Termination | DPL §8 governs. Deliberate breaches listed there end permission immediately. Other material breaches have a seven-day cure process. Reinstatement requires written approval. MITNC’s 30-day reinstatement rule does not apply. |

DPL sets out the complete terms in a single license. The upstream texts explain the design choices and impose no additional terms by reference. The local identifier `LicenseRef-Declaude-1.2` is a custom reference.

## Crawler and mining notices

For online publication, pair the reservation in §2 with appropriate machine-readable notices on resources you control. Review [Article 4 of Directive (EU) 2019/790](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX%3A32019L0790) and the rules that apply where you publish. Keep any notice consistent with the uses reserved by the rights holder.

[Robots rules](https://www.rfc-editor.org/rfc/rfc9309.html#section-1) communicate preferences to cooperating crawlers. Use access controls for private resources. Check the date and source of any network indicator and corroborate it with service records. A shared IP address or a user-agent string alone cannot establish who collected a page or whether it entered training. See [NA-STRICT Schedule A](https://github.com/48ytw4q7zg-sudo/all_license_na/blob/e2e2b02dac14d341f3eb307e6e9e0926f8bc0c92/NA-STRICT-1.0-ADDENDUM.md#9-machine-readable-reservations-and-technical-limits) for a dated example.

## Using this template

You may reproduce and distribute the unchanged DPL 1.2 text and copy and fill in the adoption forms to offer it for your projects. Keep the version and title with the text. This permission concerns the template documents only. No project code is included in this repository.

## Adoption kit

Use these forms only after confirming authority to license the specified release. Check dependencies, third-party notices, contributor permissions and prior grants. If you cannot verify ownership or support affirmative acceptance, pause adoption. Consult local counsel about enforceability, privacy, notice and mandatory law.

### 1. Release Schedule

Publish the completed schedule beside the [unchanged DPL 1.2 text](LICENSE). Replace each bracketed field. Identify a fixed artifact or source snapshot separately from the schedule to avoid a self-referential commit ID.

| Field | Complete before release |
| --- | --- |
| Licensor and copyright notice | [Rights holder, year and notice] |
| Project and release | [Name, version, fixed source revision or artifact digest] |
| Effective date | [Date and time in UTC] |
| Included materials | [Paths or versioned manifest] |
| Exclusions | [Dependencies, third-party files, user content and other exceptions] |
| Terms | [Permanent link to included DPL 1.2 and this schedule] |
| Acceptance process | [Working URL or documented signature process] |
| Private notices | [Monitored contact for incidents and requests] |

Check the recipient against §1 before acceptance and revisit eligibility when relevant ownership or control changes become known. Check whether each third-party license allows additional conditions before including its material. List any separate written permissions under §3. Preserve rights in excluded files. Give each distributed copy the full notices, terms, schedule, modification record and acceptance instructions. Link the documents in the hosted interface as well.

### 2. Acceptance example

Show the terms and schedule before an affirmative action. Make them downloadable. Do not preselect the checkbox. Offer an opportunity to request clarification and to decline. Record the accepted documents, version, identity, authority and timestamp privately, subject to applicable law. A public repository alone does not implement this process.

> I have read and accept DPL 1.2 and the attached Release Schedule for [project, release, revision] on behalf of [recipient]. I am authorized to accept and confirm that [recipient] is eligible under §1, including its ownership exclusions. I understand the exclusion of Anthropic tools across this project, the release checks, 24-month record requirement, 24-hour incident deadline and potential loss of permission.
>
> [Authorized signature or authenticated confirmation] · [UTC date and time]

### 3. Release approval

Block publication or deployment until all applicable checks pass. Use an authenticated approval, including for a solo release. Keep the record private.

- [ ] Identify the revision, schedule, acceptance record and review date. Check eligibility of the recipient and anyone given project access under §5.
- [ ] Verify contribution origins, contractor commitments and redistribution rights.
- [ ] Record allowed providers, clients and models, or explicitly record none.
- [ ] Verify indexing, subagents, automatic fallback, runtime and other routes. Disable unknown routes.
- [ ] Check crawler exclusions and access controls where applicable. Document platform limits.
- [ ] Isolate suspect work and resolve open incidents affecting this release.

> I reviewed [revision] against DPL 1.2. All applicable checks passed. The approved routes and reasons for any inapplicable checks are recorded in [private reference].
>
> [Reviewer role and signature] · [UTC date and time]

### 4. Incident report

Stop and isolate first. Use the private contact in the schedule within 24 hours of awareness. Do not post incident details in a public issue.

> Affected revision [identifier]. First known at [UTC]. Exposure window [range]. Provider and route [description]. Likely scope [categories]. Containment [actions]. Follow-up due [UTC, within seven calendar days of awareness].

Report deletion requests separately from verified deletions, unresolved copies, independent rebuilds and new checks. Keep secrets, customer data, raw prompts and source out of the report. Review §§7–8 before resuming any affected workflow.

## 中文说明

DPL 1.2 适用于权利人指定并由接受者明确接受的版本。已按 [DPL 1.1](https://github.com/a764506248/declaude-license/blob/eb687ed6c7b26ab7bfef6b142f5b025cc7a32f2a/LICENSE) 或 [DPL 1.0](https://github.com/a764506248/declaude-license/blob/v1.0.0/DPL-1.0.md) 授权的版本继续按原条款执行。

[英文条款原文](LICENSE) · [采用表格与签署示例](#adoption-kit) · [Declaude 讨论区](https://declaude.binorytools.com/#developer-roadmap)

这份协议供希望在特定项目中排除 Claude、Claude Code 及其他 Anthropic 工具的开发者使用。符合条件的接受者可商用、修改、分发和销售受许可的材料，也可提供付费托管服务。下游接收者须向权利人直接取得许可。本文为中文导读，具体以英文条款和项目发布清单为准。模板尚未经律师审查。

### 限制覆盖哪些场景

- **授权对象**　协议不给 Anthropic、其控制范围内的企业及代表其执行相关任务的代理人授予权利。不得专门为其提供受保护的项目材料。
- **持股排除默认生效**　个人或机构只要直接或间接持有 Anthropic 集团成员的受益所有权、股权、投票权益或利润权益，或者某实体被集团成员持有上述权益，即属于排除对象，不设最低比例。即使发布清单未提及，双向限制也生效。例如，某公司被集团成员持股 0.1%，该公司也在排除范围内。
- **基金例外**　仅通过分散投资的集合基金间接持有，且无法指示投资、行使治理权或主张底层证券的特定受益权益，才可适用这项例外。若股权或控制关系变化导致失去资格，应在排除期间停止依据本许可使用材料。
- **抓取与训练**　针对受限用途保留文本与数据挖掘权利，覆盖抓取、缓存、向量检索、预训练、微调、蒸馏、评测和合成数据生成。发布在线材料时应配套机器可读声明。单凭 IP 或浏览器标识无法认定访问者身份或证明训练行为。
- **开发过程**　接受协议后，受许可材料禁止交给 Claude 处理。即使不发送任何项目材料，也不能用 Claude 为该项目做规划、评审、测试、部署、运行或客户支持。用 Claude Code 调用其他模型同样受限。独立且无关的项目不在范围内。
- **间接处理**　第三方平台、代理、自动回退、后台索引和委托处理都要核实。无法查明的通道保持关闭。临时处理、零留存也不例外。
- **中间副本和成果**　明知镜像、缓存或索引中的特定副本来自违规处理时，应停止使用该副本。仅出现搜索结果并不足以认定违规。不得通过拆分、转译、换账号或只交付评测分数等方式规避限制。
- **再分发**　软件包、数据集、基准测试或模型权重中含有受保护材料时，须随附完整条款、许可标识、发布清单、修改记录、接受方式和可依法披露的来源资料。接收方须自行取得许可。托管服务应清楚显示版本并链接条款及清单。
- **发布与留档**　每次发布或部署前须由负责人签字确认，个人开发者可自行审核签字。合规记录原则上保存 24 个月。收到有具体证据的书面质疑后，五个工作日内提交适当脱敏的说明。无需交出设备、私有仓库、提示词或密钥。
- **出现问题**　即使是供应商隐瞒的路由，也要立即关闭相关通道、暂停受影响版本的分发并隔离内容。原则上在知悉后 24 小时内私下通知授权方，七个自然日内采取合理措施移除或替换受影响内容，并报告进展。独立重做受影响内容并复核后才能恢复。故意违规、绕过限制或伪造记录可能立即导致授权终止，恢复须取得书面同意。

### 怎样采用

权利人可复制完整英文协议，填写[发布清单](#1-release-schedule)，指定版本与受保护的文件，排除无权重新授权的内容，并提供明确的接受入口和私下通知渠道。先核对贡献者授权、第三方依赖、已有版本许可和当地法律。请在签署前突出提示限制、记录、通知及终止条款，并让接受者保存全文。

本仓库只发布模板，不会自动变更任何项目的授权。访问、点星、在 GitHub 上派生仓库或签署公开倡议都不能代替本协议要求的明确接受。协议保留[平台授予的权利](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#5-license-grant-to-other-users)和法定例外。由于限制使用对象和用途，请按源码可见许可证介绍，避免标注为符合 [OSI 定义](https://opensource.org/osd)的开源协议。

与 [MITNC](https://github.com/the-shop/mitnc) 和 [NA-STRICT](https://github.com/48ytw4q7zg-sudo/all_license_na/blob/main/NA-STRICT-1.0-ADDENDUM.md) 的区别见[英文对照说明](#comparison-and-credits)。DPL 1.2 统一规定商业使用权、持股排除和项目内工具限制。违约与恢复许可按第 8 条处理。
