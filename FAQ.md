# Questions about PNAL 1.0 · 常见问题

[English terms](LICENSE) · [中文译文](LICENSE.zh-CN.md) · [Adoption](README.md) · [采用指南](README.zh-CN.md)

The Anthropic Group and other Excluded Parties receive no grant under sections 2–3. Section 4 separately limits what eligible users may share with Restricted Tools.

根据第 2、3 条，Anthropic 集团及其他被排除方未获一般授权。第 4 条另行规定符合条件的使用者不得让受限工具接触哪些材料。

These examples assume reliance on PNAL unless indicated. They explain the English text and add no permissions. 以下示例以需要依赖 PNAL 为前提，不单独授予权限。

| Case | Scenario / 场景 | Result / 判断 | Section |
| --- | --- | --- | --- |
| 01 | Private chat with a covered function / 把受保护函数发给 Claude 私聊 | Prohibited even with retention off / 关闭留存仍禁止 | 4 |
| 02 | Authorize a Claude bot to read a fork or let a workspace indexer pass files to Claude / 为派生仓库授权 Claude 机器人读取，或让工作区索引器转交文件 | Prohibited even without a manual query / 未手动提问也禁止 | 4 |
| 03 | Use a cloud reseller for Claude review / 经第三方云平台用 Claude 审查 | Prohibited regardless of host / 托管方不影响判断 | 2, 4 |
| 04 | Editor offers Claude but has no Claude access or routing / 编辑器提供选项但隔离了访问和路由 | Permitted / 允许 | 2, 4 |
| 05 | Claude receives covered context via automatic fallback / 超时回退把材料转给 Claude | Breach even with training off. Disable the route immediately / 关闭训练仍违规，立即切断路由 | 4, 7 |
| 06 | Route through a contractor / 委托外包用 Claude 审查本作品 | Prohibited / 禁止 | 4 |
| 07 | Encode protected excerpts for reconstruction / 编码拆分后交给 Claude 还原 | Prohibited / 禁止 | 1, 4 |
| 08 | Use Claude to write a plug-in from an independent description, then integrate separately / 根据独立描述生成插件再自行集成 | Allowed without covered input or access. Check output rights / 不提供受许可材料或访问权限即可，须核实输出权利 | 1, 3, 4 |
| 09 | Public fork with notices, unrelated crawler visits / 合规派生仓库被无关爬虫访问 | No breach solely by publication / 单凭公开不构成违规 | 4, 5 |
| 10 | Anthropic uses the Work manually or hires a proxy to benchmark it / Anthropic 人工使用本作品或委托他人测评 | No grant for that activity / 不授予该活动许可 | 2, 3 |
| 11 | Distribute a closed-source modified covered binary / 分发含修改后作品的闭源二进制产品 | Keep full terms, notices and a change summary / 附全文、声明与修改摘要 | 3, 5 |
| 12 | Independently acquired earlier version / 另行合法取得的旧版 | Check independent license / 适用独立授权 | 6 |
| 13 | New account downloads same Work after termination / 终止后换号重新下载同一作品 | No reset / 不会恢复 | 7 |
| 14 | Compliant recipient after upstream breach / 上游违规，接收者仍合规 | Independent grant survives / 自己的授权继续有效 | 5, 7 |
| 15 | First unintentional incident of its kind on this Work / 就本作品首次发生某类无意违规 | Stop at the earlier of actual knowledge or receipt of valid notice. Correct within 30 calendar days to keep other compliant rights / 实际知悉或收到有效通知，以较早者为准。立即停止，30 个自然日内完成补救则其他合规权利持续有效 | 7 |
| 16 | Deliberate or repeat breach, or missed deadline / 故意违规、同类再犯或逾期 | Rights end immediately for the first two, at expiry for the last. Written reinstatement required / 前两者立即终止，逾期在到期时终止，须书面同意恢复 | 7 |
| 17 | Adopt unchanged terms in a new project / 新项目原文采用 | Retain license credit and identify actual project holders / 分开标明文本作者与项目权利人 | 9 |
| 18 | Rewrite the conditions but keep the PNAL label / 改写条款后仍称 PNAL | Not authorized / 未获授权 | 9 |
| 19 | Isolated review of unchanged English terms or an unchanged reference translation issued by the PNAL reference project / 单独审阅未修改的英文条款或 PNAL 参考项目发布的未修改参考译文 | Only explanation, translation or compliance review without project context / 仅限无项目上下文的解释、翻译或合规审查 | 4, 9, 10 |
| 20 | Breach on project A, unrelated project B / 在项目 A 违规，项目 B 与其无关 | No automatic loss for B / 不自动终止 B 的授权 | 7 |
| 21 | Analyze a combined binary, crash trace, dump, repository index or mixed patch with Claude / 用 Claude 分析合并二进制、崩溃栈、转储、全仓索引或混合补丁 | If it contains protected material, isolate and remove that material first. Independent modules alone are outside PNAL / 如含受保护内容，须先隔离并剥离。独立模块单独处理不受限 | 1, 4, 5 |
| 22 | Training a different provider's model / 训练无关公司的模型 | No general AI ban. Check rights and data separately / 无全面 AI 禁令，仍须另核权利与数据 | 1, 3, 4, 6 |
| 23 | Independent public crawl vs. inherited Claude PR bot / 外部自行抓取与组织继承的 Claude 审查机器人 | Publication alone is allowed. Disable inherited access before importing. Assess who enabled it / 合规公开本身允许，导入前关闭继承权限，按各方行为判断 | 4, 5, 6 |
| 24 | Accidental IDE or gateway transfer / IDE 或网关误传 | Stop, fix, clear copies and request deletion where offered within the same 30 days. Keep timestamps without code / 立即停发，同一 30 天内排错、清理并按渠道申请删除，留存时间记录且不附源码 | 4, 7 |
| 25 | Ship MIT or Apache-2.0 dependencies or combine with GPL code / 随附 MIT、Apache-2.0 依赖或与 GPL 代码组合 | Preserve separate terms. A single GPL-covered work generally needs separate permission / 保留独立条款。合成适用 GPL 的单一作品通常须另获许可 | 1, 3, 5, 6 |
| 26 | An Anthropic employee uses the Work for an unrelated personal hobby / Anthropic 员工为无关的个人爱好使用本作品 | Employment alone does not exclude the person. Work for the group is excluded. Tool restrictions still apply / 不因雇佣关系本身被排除。代表集团行事不获授权，私人使用仍须遵守工具限制 | 2, 3, 4 |
| 27 | A README mixes access rules with protected code / README 同时包含访问规则与受保护代码 | Isolate the minimum rules needed for compliance before access. No full-file scan / 先提取合规必需的规则，不得让受限工具扫描整份文件 | 4 |

## Who controls access? / 谁控制访问？

**02, 05, 23.** Check inherited Apps, webhooks, background indexing and fallback before opening or importing a project. If you cannot disable them, use an isolated workspace or ask the administrator first. An organization that enables access is assessed separately from an individual who neither enabled nor directed it. An unused model option alone is fine. An active read grant is enough even without a query. Unsolicited crawling does not authorize the crawler. Retain applicable targeted signals when redistributing online under sections 5–6.

打开或导入前，检查继承的应用、Webhook、后台索引和自动回退。无权关闭时，先使用隔离环境或联系管理员。启用访问的组织与未启用也未指使访问的个人分别判断。仅有未使用的模型选项无妨，授予实际读取权限即触及限制。外部自行抓取不意味着爬虫获得授权。在线再分发时按第 5、6 条保留适用的定向标记。

## How much may I share? / 可以分享多少？

**07, 11, 21.** A small but essential part can be substantial. Consider related excerpts together. When unsure, include the full license, applicable credits, scope and changes. For smaller protected excerpts, section 5 permits an accessible link to this exact edition with PNAL identification, credits and change notices. No size threshold permits Claude processing. A trace containing only independent facts is different from one that reproduces code.

短小但关键的部分也可能具有实质性。相关节选应合并考量。有疑问时附完整许可、适用署名、范围和改动说明。较小的受保护节选可依第 5 条标明 PNAL 版本、署名及修改说明，并提供接收者可访问的该版全文链接。没有可交给 Claude 处理的受保护片段长度门槛。仅含独立事实的堆栈记录与复现代码的记录应分别判断。

## When does the correction period start? / 补救期从何时起算？

**15, 16, 24.** For an actual breach, use the earlier of first actual knowledge and first receipt of a valid notice. The notice must be verifiable, come from an affected Licensor or its authorized representative and clearly identify the Work and conduct. Sending alone does not prove receipt. A notice alone does not prove a breach.

违规成立时，以首次实际知悉违规和首次收到有效通知中较早的时间为准。通知须可核验，由受影响的许可人或其授权代表发出，并明确指出作品与具体行为。仅凭发出通知不能证明已收到，仅凭通知也不能认定违规。

If you discover a misroute on May 2 and receive valid notice on May 6, May 2 controls. If you receive valid notice on May 2 and discover the same misroute yourself on May 6, May 2 still controls. Stop immediately in either case. The 30 calendar days cover correction only for a qualifying first unintentional incident. Later notices do not restart the period.

如果你在 5 月 2 日发现误传，5 月 6 日收到有效通知，起算日是 5 月 2 日。反过来，5 月 2 日收到有效通知，5 月 6 日才自行发现同一误传，仍从 5 月 2 日起算。两种情况均须立即停止，只有符合条件的同类首次无意违规才适用 30 个自然日的补救期。后续通知不重新起算。

## What counts as a repeat? / 怎样认定再犯？

**13–16, 24.** For each user and Work, section 4 incidents form one kind and section 5 incidents another. A continuous series from one cause before the section 7 starting point counts once. Continuing after that point or routing again through another provider counts as a repeat. Each kind involved must qualify separately. A prior missing credit alone does not use up the first section 4 correction opportunity. Past liability may remain.

对同一使用者和作品，第 4 条与第 5 条各算一类。第 7 条起算时点前同一原因引起的连续行为算一次。此后继续，或换服务商后再次转发，都算再犯。涉及多类时须分别满足条件。此前仅漏署名不消耗第 4 条的首次补救机会。过往责任仍可能存在。

**24.** Immediately disconnect access. Fix routing, indexing or process errors. Clear affected local copies, caches and account sessions under your control. Restore missing terms, notices and required signals. If eligible for correction, complete all applicable steps reasonably within your control within the 30 calendar days set by section 7. Submit deletion requests by the same deadline to providers or gateways that offer a channel. Their delay or refusal alone does not defeat timely correction. Keep ticket IDs and timestamps for discovery, notice receipt, disconnection, cleanup and deletion requests. Never paste affected code into public issues or external tickets as evidence.

立即断开访问，修复路由、索引或流程问题。清理可控的涉事本地副本、缓存及账号会话。补全条款、声明及应保留的标记。符合补救条件时，须在第 7 条规定的 30 个自然日内完成全部合理可控的适用措施，并在同一期限内向设有申请渠道的服务商或网关提交删除申请。对方延迟或拒绝本身不影响及时补救。建议保留发现、收到通知、断开、清理及申请时间和工单号。不要在公开 Issue 或外部工单中粘贴涉事代码举证。

## Can a tool read a notice in a mixed repository? / 混合仓库中的声明可以被读取吗？

**27.** Before granting access, test each line in a local copy. If the tool can still identify and follow all applicable restrictions without a line, omit it. For example, a path exclusion may suffice without the implementation example beneath it. Apply this test to the final selection as a whole.

先在本地副本中尝试删去一行。如果删去后工具仍能识别并遵守所有适用限制，就不提供这一行。例如，路径排除规则本身可能已经足够，无须提供下方的实现示例。最后再对选出的内容整体核对一次。

**02, 04, 23.** Under section 4, share only the rules or notice text necessary for compliance. This covers a crawler parsing a targeted exclusion or an editor checking access limits. If only `src/core/` is covered, a notice at the root does not extend PNAL to `src/ui/`. Extract the notice first if a README also contains protected examples. Do not let the tool read the file to find that passage. The exception grants no repository access.

依第 4 条，只可提供合规所必需的规则或声明内容。例如，爬虫可解析定向排除规则，编辑器可核对访问限制。若只有 `src/core/` 受限，根目录的声明不会使 `src/ui/` 也适用 PNAL。README 中若另有受保护示例，请先单独提取声明，不得让工具读取整个文件来寻找该段。本例外不授予仓库访问权限。

## What may I send for review? / 审阅时可以提交什么？

**19.** In a fresh session with no project access, paste the qualifying full text or an exact excerpt and ask “Explain section 7.” No third-party translations, project notices, drafts, code, repository links for retrieval or other context. No training, evaluation, research or retention for reuse. The English text controls.

在不带项目访问权限的全新会话中，可贴入符合条件的全文或原样节选，请求“解释第 7 条”。不得附第三方译文、项目声明、草案、代码、供抓取的仓库链接或其他上下文。不得训练、评估、研究或留存复用。以英文正文为准。

**19.** A translation returned under section 9 may ship with your project after a human checks it against the English original. Include the complete unchanged English terms. Mark the translation non-authoritative and do not claim the reference project issued it. The ban on project context applies to the review request. Even a verified third-party translation remains ineligible for submission to a Restricted Tool.

第 9 条下取得的译文经人工对照英文核实后，可随项目分发。须附完整未改动的英文原文，标明译文不具权威效力，不得冒称由参考项目发布。不得附带项目上下文的要求适用于审阅请求。即使已核实，第三方译文仍不得提交给受限工具。

## Does a personal account change eligibility? / 使用私人账号会改变许可资格吗？

**26.** An employee may use the Work for a personal project unrelated to their duties or the group’s interests, subject to PNAL. Using a home computer to run an evaluation at the group’s direction or knowingly for its direct benefit is excluded, even without Claude. A personal account does not change either result.

员工可以依约在与其职责及集团利益无关的个人项目中使用本作品。若受集团指示或明知为集团的直接利益而在家用电脑上开展评测，即使不用 Claude，该活动也不获授权。私人账号不改变上述判断。

## Which other rights matter? / 还要核对哪些权利？

**10, 12, 22, 25.** Employment alone does not exclude unrelated private activity. Acting for an Excluded Party does. Check earlier grants, platform rights, statutory exceptions and upstream obligations for the specific act. Merely hosting files together differs from distributing a single combined work. See the [compatibility notes](README.md) and [中文说明](README.zh-CN.md).

仅有雇佣关系不排除无关的私人活动。代表被排除方行事则不同。应针对具体行为核对旧版授权、平台权限、法定例外及上游义务。同仓存放和作为单一组合作品分发应分别判断。详见[英文兼容性说明](README.md)和[中文说明](README.zh-CN.md)。
