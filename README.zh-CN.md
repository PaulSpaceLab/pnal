# 排除 Anthropic 的公共许可证 1.0

**源码可用 · 可依约商用 · 未获 OSI 批准**

[![No Anthropic](https://img.shields.io/badge/No-Anthropic-C62828)](LICENSE)

“公共”指面向公众提供许可。版权仍归权利人所有，作品不会因此进入公有领域。PNAL 不符合 [OSI 开源定义](https://opensource.org/osd)，无须公开应用源码。

**你的作品，你定规则。拒绝 Anthropic。**

[English guide](README.md) · [英文正文](LICENSE) · [快速采用](#快速采用) · [包管理器配置](#包管理器配置) · [进阶保护](#进阶保护) · [常见问题](FAQ.md)

- **允许**　符合条件者可免许可费使用、修改、分发和销售作品，包括用于闭源产品。通常也可以使用其他 AI 工具。
- **排除**　Anthropic 集团及第 2 条定义的其他被排除方不享有一般授权。
- **限制**　不得让 Claude 等受限工具接触受许可材料，包括通过第三方服务接入。有限例外见[第 4、9 条](LICENSE)。

自定义标识 `LicenseRef-PNAL-1.0`。除强制性法律另有规定外，以英文正文为准。

## 相关许可方案

如果您正在了解 [MITNC-1.0（MIT + NO CLAUDE License）](https://github.com/the-shop/mitnc) 或其他限制 Anthropic 访问公开作品的许可证，PNAL 1.0 提供了另一种独立方案，明确限制 Claude 对受保护内容的处理，包括私人使用，并提供双语文档和实施模板。

权利人可以根据自身需求选择不同的许可方案。

## 快速采用

切换前，逐项核对代码贡献和依赖的授权。缺少必要权限时，先取得授权或排除相关文件。切换许可不会撤回旧版本已授予的权利。

1. **原样复制 [LICENSE](LICENSE)** 到项目根目录。保留标明许可文本作者 Paul 的版权行。在下一步单独写明软件的权利人。
2. **用 [NOTICE 示例](templates/NOTICE.example) 编写自己的 `NOTICE`**。填写项目名、权利人、首个适用版本或提交、覆盖路径和排除项。需要纳入的数据、权重或图片须明确列出。删除无关示例，联系方式可选。
3. **更新 [README](templates/README.example.md) 和[包元数据](#包管理器配置)**。替换与项目当前授权冲突的徽章和标签，保留第三方许可与声明。检查发布包是否包含 `LICENSE`、自己的 `NOTICE` 和必须保留的上游声明。

**局部采用示例。** 假设从 `v2.0.0` 起只对 `src/core/` 和 `tests/core/` 采用 PNAL，就在 `NOTICE` 中列明这两个路径。将 `third_party/parser/` 单列为沿用原 MIT 许可，并注明 `src/ui/` 适用的独立条款。把模板复制到根目录不会扩大许可范围。

本参考项目的 [NOTICE](NOTICE) 说明了模板复用权限。符合条件的采用者可修改模板，无须照搬该声明或记录模板改动。

### 可选徽章

将以下 Markdown 复制到项目根目录的 README。该徽章链接到项目自己的 `LICENSE`。若文件位于其他目录，请调整链接。徽章由 Shields.io 提供，只用于展示，不能替代许可全文或声明。

```markdown
[![No Anthropic](https://img.shields.io/badge/No-Anthropic-C62828)](LICENSE)
```

## 许可范围与工具限制

第 2 至第 4 条分别说明谁能获得授权、工具可以接触哪些内容。被排除方即使纯人工使用或使用其他模型，也未获得第 3 条授权。与相关职责及利益无关的个人使用，不因雇佣关系本身而被排除。其他 AI 工具通常可以使用，仍须核对参与方、用途及相关权利。

| 场景 | PNAL 下的判断 |
| --- | --- |
| 根据独立描述用 Claude 编写插件 | 未向工具提供受许可材料或访问权限即可。请核实输出权利，再另行集成。 |
| 使用带有 Claude 选项的编辑器 | Claude 无权访问本作品且未收到受许可内容时允许。 |
| 给 Claude Code 读取权限，或接入可读取作品的 Claude 审查机器人 | 即便还没提问也禁止。索引、中间服务、自动回退、私人使用和零留存同样适用。 |
| 合规公开发布后被外部爬虫自行抓取 | 未接入、配置、指使或授权该访问时，仅因公开发布不构成违规。 |
| 出售含修改后的本作品的二进制产品 | 附上完整条款、适用声明及修改摘要。无须公开源码。 |

**第 4 条的合规读取。** 仅为核对并遵守限制，受限工具及被排除方也可以读取必要的访问规则及许可声明，包括自行编写和基于模板制作的声明。允许访问前，请先单独提取相关内容。声明不会开放整个仓库，也不会把独立文件纳入 PNAL。

**第 9 条的单独审阅例外**允许符合条件者提交未改动的英文条款或本参考项目发布的未改动参考译文，可提交全文或原样节选，仅供解释、翻译或合规审查。只能附通用指令，不得附带项目上下文、草案或仓库访问权限，不得用于训练、评估或研究。

通过上述例外获得的译文，经人工对照英文核实后可随项目分发。须附完整未改动的英文原文，标明译文不具权威效力，不得冒称由本项目发布。不得将第三方译文提交给受限工具。

## 包管理器配置

以下示例适用于整个包采用 PNAL 的情况。按构建工具选择一项，将字段合并到现有配置。混合许可项目须保留各部分的独立条款。以下假设 `LICENSE` 和 `NOTICE` 与包配置文件在同一目录。

### npm · package.json

```json
{
  "license": "SEE LICENSE IN LICENSE"
}
```

[npm 许可字段说明](https://docs.npmjs.com/cli/v11/configuring-npm/package-json/#license) · 如有 `files` 列表，在保留原条目的基础上加入 `NOTICE`。运行 `npm pack --dry-run`，核对清单中是否包含两个文件。

### Python · pyproject.toml

```toml
[project]
license = "LicenseRef-PNAL-1.0"
license-files = ["LICENSE", "NOTICE"]
```

[Python 打包指南](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/#license-and-license-files) · 使用支持 PEP 639 的构建后端。在 `license-files` 中保留必要的第三方声明匹配规则。请同时检查源码分发包和 wheel 包。

### Rust · Cargo.toml

```toml
[package]
license-file = "LICENSE"
```

[Cargo 配置说明](https://doc.rust-lang.org/cargo/reference/manifest.html#the-license-and-license-file-fields) · 用 `license-file` 指向自定义许可文本，移除与之冲突的包级 `license` 字段。运行 `cargo package --list`，确认打包规则包含 `NOTICE`。

**源码文件头和扫描工具。** 工具支持时，可在受许可文件的头部注释中加入 `SPDX-License-Identifier: LicenseRef-PNAL-1.0`。给扫描工具配置该标识对应的准确许可文本。[GitHub 的许可检测](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)可能无法识别 PNAL，请在 README 显眼位置写清名称和适用范围。

## 进阶保护

### 团队协作与合并请求

把[贡献指南示例](templates/CONTRIBUTING.example.md)复制到 `CONTRIBUTING.md`，把 [PR 检查表](templates/PULL_REQUEST_TEMPLATE.example.md)复制到 `.github/pull_request_template.md`，再按项目调整。模板用于提醒贡献者确认合规。若要阻止漏勾的 PR 合并，需增加校验任务并设为[必需的状态检查](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)。勾选记录只能说明提交者作出了声明，无法证明工具实际访问过哪些内容。

### 编辑器与自动接入

按编辑器语法调整 [AI_IGNORE 示例](templates/AI_IGNORE.example)。禁用可能暴露受许可文件的 Claude 回退、索引、继承的机器人及其他集成。导入或派生仓库前请核对访问权限。

处理独立文件时，可在隔离的工作区中按需调整[项目配置示例](templates/claude-settings.example.json)。将拒绝规则合并到 `.claude/settings.json`，保留已有保护，覆盖所有受限路径及副本。示例假定会话主工作目录为仓库根目录。从子目录启动或移动会话可能改变路径基准。若改用用户级设置，`/src/core/**` 会相对于 `~/.claude/` 解析。详见 [Claude Code 权限说明](https://code.claude.com/docs/en/permissions)。

请先用模拟文件测试。`.claudeignore` 不会执行这些规则。Shell 命令及外部工具仍可能接触被拒绝的文件。敏感内容应通过独立工作副本、文件系统权限或沙箱隔离。不得为测试配置而开放受许可材料。

### 自托管站点

对可控站点，可将 [robots 示例](templates/robots.example.txt) 合并到站点根目录的 `/robots.txt`。核对[现行爬虫名称](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)，规则仅覆盖相关路径。仓库文件不能设置 GitHub 的根规则。落实第 6 条时，可按需使用定向元数据。仅打算实施 PNAL 范围的保留时，应避免全面拒绝挖掘。按第 5 条保留适用标记。

## 常见问题

**引用一小段时，许可全文可以换成链接吗？** 按第 5 条，较小的受保护节选须保留适用的署名和修改说明，标明 PNAL 1.0，并提供全文或指向该版全文的有效链接。在 GitHub 打开对应版本的 `LICENSE`，[按 Y 取得指向该次提交的永久链接](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files)。确认接收者能打开链接，访问受限时请附全文。相关节选须合并考量。分发本作品或实质性部分时须附完整许可。

**违规后何时开始计时？** 第 7 条以首次实际知悉违规和首次收到有效通知中较早的时间为准。通知须可核验，由受影响的许可人或其授权代表发出，并明确指出作品与具体行为。仅凭发送不能证明已收到，仅凭通知不能证明违规。须立即停止违规，起算时点后继续或重新实施即为再犯。

同一作品每类首次无意违规，整改期间其他合规使用权继续有效。须在该时点后的 30 个自然日内完成合理可控的适用补救措施，有渠道时按期提交删除申请。故意违规或同类再犯立即终止授权，逾期未改在期限届满时终止。终止后须书面同意方可恢复。详见第 7、8 条的补救规则和责任限制。

实际知悉与收到通知的先后顺序、员工私人使用、合规读取的最小范围等场景详见 [27 个案例](FAQ.md)。

## 与其他许可证的兼容性及代码组合

- **MIT、BSD、ISC 和 Apache-2.0** 组件通常可以保留各自条款，与 PNAL 代码一同分发。请在 `Separate terms and exclusions` 列明，保留上游许可、署名、修改声明及按要求须保留的 Apache NOTICE 内容。
- **GPL-2.0、GPL-3.0 和 AGPL-3.0** 通常不允许将带有 PNAL 附加限制的代码合并成适用上述条款的单一作品分发。请另获相关权利人许可，或保持作品独立。单纯聚合应另行判断。使用 LGPL 库还须核查版本、链接、替换、重新链接及逆向工程要求。
- **专利与商标** 均未在第 3 条明示授权。如有需要，请另行取得书面授权，并在项目声明中标明。

## 许可正文与项目信息

[英文许可全文](LICENSE) · [中文参考译文](LICENSE.zh-CN.md) · [参考项目声明](NOTICE) · [参与 PNAL 项目](CONTRIBUTING.md)

公开托管会让第三方取得文件。PNAL 和爬虫信号都无法保证保密、合规或实际删除。敏感材料应保持私有。平台授权、法定例外及独立许可各有适用范围。请结合第 6、8 条及适用法评估，必要时咨询专业人士。联系方式见参考项目声明，请勿在 Issue 中披露敏感证据。
