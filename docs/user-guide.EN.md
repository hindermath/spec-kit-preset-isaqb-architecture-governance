# iSAQB Architecture Governance – User guide

<!-- current-package: 0.2.6 -->

[Deutsch](user-guide.md) · [English overview](../README.EN.md) · [Technical reference](../README.md)

**v0.2.6** · [Release](https://github.com/hindermath/spec-kit-preset-isaqb-architecture-governance/releases/tag/v0.2.6) · [Version notes v0.2.6](release-0.2.6-validation.md) · [Earlier record v0.2.4](release-0.2.4-validation.md)

[Start](#start) · [Example](#example) · [Terms](#terms) · [Roles](#routing) · [Troubleshooting](#help) · [Sources](#references)

<a id="start"></a>

## First steps

Turn a quality goal into a situation you can test.

For first-year apprentices and above in all four IHK IT occupations. No Spec Kit experience is needed. A preset adds templates or rules to your project.

For IT specialists (application development, systems integration, data and process analysis, digital networking), IT systems electronics technicians, IT systems management trainees and digitalisation management trainees.

Open the root of your initialized Spec Kit project, the folder containing `.specify`. Check the path with `Get-Location` in PowerShell 7 or `pwd` in Bash.

Check the installation with these two terminal commands first. If the preset is missing, see [installation](../README.EN.md).

~~~text
specify preset info isaqb-architecture-governance
specify preset resolve runtime-view-template
~~~

Expect `info` to show `isaqb-architecture-governance` at v0.2.6. `resolve` shows which source provides the template. Check that source before use. If it differs, check the project profile first.

<a id="example"></a>

## Worked example

“Fast” is too vague for a queue. For example, agree that at ten jobs per minute each job should receive a response within two seconds. Record the target and the measurement separately.

Name asynchronous processing, existing architecture files and affected quality goals.

Example for your AI assistant chat. Replace sample paths and use only approved data.

~~~text
For asynchronous jobs use runtime-view-template, quality-scenarios-template and architecture-decision-template. Reuse existing docs/architecture files and plan failure-case tasks.
~~~

**Check the result**

Runtime view, quality scenarios and the decision explain order, failures and alternatives. The agent does not deterministically select starters from a feature name.

Discuss open questions. Get the required approval before making changes or delivering work.

<a id="terms"></a>

## Terms and evidence

- **arc42:** Structure for architecture documentation, not a required pile of empty files.
- **CPSA-F:** Software-architecture fundamentals from the iSAQB curriculum; the preset is not an examination or certification.
- **ADR:** Architecture Decision Record: decision, alternatives and consequences.

A checksum (hash) helps you detect changes to a file. Keep the original evidence. Where used, `Applicable` means relevant, `N/A` needs a reason and `Open` means unresolved. Record who will follow up and what they should do.

<a id="routing"></a>

## Commands and roles

A role describes the type of task. The table shows the assignments in [model-routing.json](../model-routing.json).

| Command | Role |
|---|---|
| `speckit.specify` | `frontier-reasoning` |
| `speckit.plan` | `frontier-reasoning` |
| `speckit.tasks` | `frontier-reasoning` |

Installation leaves the model unchanged. Where roles overlap, the autonomous workflow uses the strongest required role. Priority orders templates. Even an access check can use quota and needs separate approval.

<a id="help"></a>

## Troubleshooting

If a starter is missing, check its registered manifest name. Evidence must explain the specific case; do not duplicate suitable existing documents.

If a command is missing, compare the installed version with the package details. Ask your mentor if unsure. Keep the checks enabled.

The goals are clear language at CEFR B2 and the applicable WCAG 2.2 AA criteria. Check keyboard navigation and screen reader output. List any tests you could not perform.

<a id="references"></a>

## Sources and templates

- [`architecture-vision-template`](../templates/architecture-vision-template.md)
- [`context-view-template`](../templates/context-view-template.md)
- [`building-block-view-template`](../templates/building-block-view-template.md)
- [`runtime-view-template`](../templates/runtime-view-template.md)
- [`deployment-view-template`](../templates/deployment-view-template.md)
- [`quality-scenarios-template`](../templates/quality-scenarios-template.md)
- [`architecture-decision-template`](../templates/architecture-decision-template.md)
- [`architecture-risks-template`](../templates/architecture-risks-template.md)

These names identify available starters; they are not an instruction to create every file. Reuse existing suitable evidence. JSON field names remain technical identifiers, not translated keys.

- [Manifest and prerequisites](../preset.yml)
- [Stable command-role contract](../model-routing.json)
- [Documentation scope, review and test limits](documentation-closeout.md)
