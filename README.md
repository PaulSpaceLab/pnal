# Public No-Anthropic License 1.0

**Source-available · Commercial use permitted under the terms · Not OSI-approved**

[![No Anthropic](https://img.shields.io/badge/No-Anthropic-C62828)](LICENSE)

“Public” describes the license offer. Copyright stays with the holders. PNAL does not place the Work in the public domain or meet the [Open Source Definition](https://opensource.org/osd). You can keep your application private.

**Your work. Your rules. No Anthropic.**

[中文指南](README.zh-CN.md) · [English terms](LICENSE) · [Quick start](#quick-start) · [Package configuration](#package-configuration) · [Advanced protection](#advanced-protection) · [FAQ](FAQ.md)

- **Permitted for eligible users** — use, modify, distribute and sell the Work royalty-free, including in closed-source products. Other AI tools are generally allowed.
- **Excluded from the general grant** — the Anthropic Group and other Excluded Parties defined in section 2.
- **Restricted access** — keep covered material out of Claude and other Restricted Tools, even through third-party services. See the narrow exceptions in [sections 4 and 9](LICENSE).

Custom identifier `LicenseRef-PNAL-1.0`. The English text controls, subject to mandatory law.

## Related Licensing Approaches

If you are exploring [MITNC-1.0 (MIT + NO CLAUDE License)](https://github.com/the-shop/mitnc) or other licensing approaches that restrict Anthropic's access to published work, PNAL 1.0 offers an independent alternative with explicit restrictions on Claude processing, including private use, along with bilingual documentation and practical adoption templates.

Each license reflects a different policy choice for rights holders.

## Quick start

Before switching, check your rights in each contribution and dependency. Obtain any missing permissions or exclude the affected files. Earlier grants remain in effect for the material they cover.

1. **Copy [LICENSE](LICENSE) unchanged** to your project root. Keep the copyright line naming Paul as the author of the license text. Identify your software’s rights holders in the next step.
2. **Write your own `NOTICE`** from [NOTICE.example](templates/NOTICE.example). Name the project, rights holders, first covered version or commit, covered paths and exclusions. Explicitly list any covered data, weights or images. Remove unused examples. Contact details are optional.
3. **Update your [README](templates/README.example.md) and [package metadata](#package-configuration).** Replace conflicting project badges and labels. Keep third-party licenses and notices intact. Check that the release includes `LICENSE`, your `NOTICE` and required upstream notices.

**Example of partial adoption.** If coverage starts with `v2.0.0` and applies only to `src/core/` and `tests/core/`, name both paths in `NOTICE`. List `third_party/parser/` under its original MIT terms. Specify any separate terms for `src/ui/`. Copying a template to the root does not expand coverage.

Our [reference NOTICE](NOTICE) explains how to reuse the templates. Eligible adopters can adapt them without copying that notice or documenting template edits.

### Optional badge

Copy this Markdown into your root README. The badge links to your own `LICENSE`. Adjust the link if the files are in different directories. The image is hosted by Shields.io and cannot replace the terms or notices.

```markdown
[![No Anthropic](https://img.shields.io/badge/No-Anthropic-C62828)](LICENSE)
```

## What PNAL allows

Sections 2–4 distinguish who receives rights from what a tool may access. Excluded Parties receive no section 3 grant, even for manual work or use with another model. Employment alone does not exclude unrelated personal use. Other AI tools are generally allowed, subject to the parties, purpose and rights involved.

| Situation | Rule under PNAL |
| --- | --- |
| Write a plug-in using Claude from an independent description | Allowed if no covered material or access reaches the tool. Verify output rights and integrate separately. |
| Use an editor with a Claude option | Allowed when Claude has no access to the Work and receives no covered context. |
| Grant Claude Code read access or enable a Claude review bot | Prohibited even before the first query. This also covers indexing, intermediaries, fallback, private use and zero retention. |
| Publish with notices and receive an unsolicited crawler visit | Publication alone is no breach if you did not integrate, configure, direct or authorize access. |
| Sell a modified covered binary | Include the full terms, applicable notices and a summary of changes. No source release is required. |

**Compliance reading under section 4.** Even a Restricted Tool or an Excluded Party may read the minimum access rules and license notices needed to follow restrictions. This includes original and template-based notices. Separate the relevant lines from other content before allowing access. A notice never opens an entire repository or expands PNAL to independent files.

**Isolated review under section 9** allows eligible users to submit unchanged English terms or an unchanged reference translation issued by this project, in full or as an exact excerpt, for explanation, translation or compliance review. Add only a generic instruction. No project context, drafts, repository access, training, evaluation or research.

Translations produced under this exception may accompany a project after human verification against the English text. Supply the complete unchanged English text, mark the translation non-authoritative and never present it as issued by this project. Do not submit third-party translations to Restricted Tools.

## Package configuration

Use the example for your build system when PNAL covers the package. Merge the fields into your existing manifest. Preserve separate terms for mixed packages. These examples assume `LICENSE` and `NOTICE` are beside the manifest.

### npm · package.json

```json
{
  "license": "SEE LICENSE IN LICENSE"
}
```

[npm license field](https://docs.npmjs.com/cli/v11/configuring-npm/package-json/#license) · If you use a `files` list, include `NOTICE` alongside your existing entries. Run `npm pack --dry-run` and check both files in the listing.

### Python · pyproject.toml

```toml
[project]
license = "LicenseRef-PNAL-1.0"
license-files = ["LICENSE", "NOTICE"]
```

[Python packaging guide](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/#license-and-license-files) · Use a build backend that supports PEP 639. Keep any required third-party notice patterns in `license-files`. Inspect both the source distribution and the wheel.

### Rust · Cargo.toml

```toml
[package]
license-file = "LICENSE"
```

[Cargo manifest reference](https://doc.rust-lang.org/cargo/reference/manifest.html#the-license-and-license-file-fields) · Use `license-file` for the custom text. Remove any conflicting package-level `license` field. Run `cargo package --list` and check that your packaging rules include `NOTICE`.

**Source headers and scanners.** Where supported, add `SPDX-License-Identifier: LicenseRef-PNAL-1.0` in a source comment on covered files. Configure scanners to resolve this custom identifier to the exact text. [GitHub’s license detection](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository) may not recognize PNAL. Keep the license name and scope visible in your README.

## Advanced protection

### Contributions and pull requests

Adapt the [contribution guide](templates/CONTRIBUTING.example.md) as `CONTRIBUTING.md` and the [PR checklist](templates/PULL_REQUEST_TEMPLATE.example.md) as `.github/pull_request_template.md`. The template prompts contributors to confirm compliance. To block merges when boxes are unchecked, add a validation job and make it a [required status check](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets). A checked box records the contributor’s statement. It cannot verify what a tool accessed.

### Editors and automated access

Adapt [AI_IGNORE.example](templates/AI_IGNORE.example) to your editor. Disable Claude fallback, indexing, inherited bots and other integrations that could expose covered files. Check repository permissions before importing or forking.

For an isolated workspace with independent files, adapt the [project settings example](templates/claude-settings.example.json). Merge its deny rules into `.claude/settings.json` without replacing existing safeguards. Include every covered path and copy. The sample assumes the repository root is the session’s primary working directory. Starting in a subdirectory or moving the session can change that base. In user settings, `/src/core/**` instead resolves under `~/.claude/`. See [Claude Code permissions](https://code.claude.com/docs/en/permissions).

Test with dummy files first. A `.claudeignore` file does not enforce these rules. Shell commands and external tools may still reach denied files. Isolate sensitive content using separate checkouts, filesystem permissions or a sandbox. Do not grant access to covered material to test the setup.

### Self-hosted sites

On a site you control, optionally merge [robots.example.txt](templates/robots.example.txt) into the site's `/robots.txt`. Check [current crawler names](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) and limit rules to covered paths. A repository file cannot set GitHub's root rules. For section 6, use targeted metadata where available. Avoid blanket mining opt-outs if you intend only PNAL's scope. Preserve applicable signals under section 5.

## Frequently asked questions

**Can I link to the terms for a short excerpt?** Under section 5, smaller protected excerpts must retain applicable credits and change notices, identify PNAL 1.0 and provide the full terms or a working link to this exact edition. On GitHub, open `LICENSE` at the intended revision and [press Y for a commit permalink](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files). Check that recipients can open it. Include the full text if access is restricted. Consider related excerpts together. For the Work or a substantial part, include the complete license.

**When does the clock start?** Section 7 uses the earlier of first actual knowledge of a breach and first receipt of a valid notice. The notice must be verifiable, come from an affected Licensor or its authorized representative and clearly identify the Work and conduct. Sending alone does not prove receipt. Notice alone does not prove a breach. Stop immediately. Continuing after that point or starting again is a repeat.

For the first unintentional incident of each kind on the same Work, otherwise compliant rights continue during correction. Complete all applicable steps reasonably within your control within 30 calendar days after that point, including timely deletion requests where available. Deliberate or repeat breaches end rights immediately. A missed deadline ends them at expiry. Written reinstatement is then required. See sections 7–8 for details and liability limits.

See the [27 cases](FAQ.md) for examples of notice timing, employees’ personal use and the minimum a tool may read for compliance.

## Compatibility and combining code

- **MIT, BSD, ISC and Apache-2.0.** These components can generally accompany PNAL code under their own terms. Identify them under `Separate terms and exclusions`. Preserve upstream licenses, credits, change notices and any required Apache NOTICE content.
- **GPL-2.0, GPL-3.0 and AGPL-3.0.** PNAL's additional restrictions generally prevent distribution as one work subject to those terms. Obtain separate permission from the relevant holders or keep the works independent. Mere aggregation is different. For LGPL libraries check the version, linking, replacement, relinking and reverse-engineering requirements.
- **Patents and trademarks.** Section 3 grants neither expressly. Obtain a separate written grant if needed and identify it in your notice.

## Legal terms and project information

[Full English license](LICENSE) · [Chinese reference translation](LICENSE.zh-CN.md) · [Reference project notice](NOTICE) · [Contributing to PNAL](CONTRIBUTING.md)

Public hosting exposes files to third parties. Neither PNAL nor crawler signals guarantee confidentiality, compliance or deletion. Keep secrets private. Platform permissions, lawful exceptions and independent licenses retain their own scope. Review sections 6 and 8 and seek advice for your jurisdiction before relying on these terms. Follow the contact guidance in the reference notice and keep sensitive evidence out of issues.
