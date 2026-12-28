# iSAQB Architecture Governance

[Deutsch](README.md) · [User guide](docs/user-guide.EN.md) · [Technical reference](README.md#technische-referenz--technical-reference)

Turn a quality goal into a situation you can test.

## Before you start

Use a project already set up with Spec Kit `>=0.8.0`. Open the folder containing `.specify`. Check the path with `Get-Location` in PowerShell 7 or `pwd` in Bash.

Run `specify preset list`. If the preset is present, check its version with `specify preset info isaqb-architecture-governance`. This guide covers **v0.2.6**. If your project uses a different version, check with your team before updating.

## Installation

If the preset is missing, check the [installation instructions and alternatives](README.md#preset-install), the [requirements](preset.yml), the project rules and the approved archive first. Use the following command once, with permission, in PowerShell 7 or Bash. Priority 30 controls how Spec Kit combines templates.

```text
specify preset add --from https://github.com/hindermath/spec-kit-preset-isaqb-architecture-governance/archive/refs/tags/v0.2.6.zip --priority 30
```

[Verify the installed version and template](docs/user-guide.EN.md#start). If the selected source differs from the one you expect, [check the installation](docs/user-guide.EN.md#help) before continuing.

## Example

“Fast” is too vague for a queue. For example, agree that at ten jobs per minute each job should receive a response within two seconds. Record the target and the measurement separately.

[Try the worked example](docs/user-guide.EN.md#example) · [Check commands and roles](docs/user-guide.EN.md#routing)

[Release](https://github.com/hindermath/spec-kit-preset-isaqb-architecture-governance/releases/tag/v0.2.6) · [Version notes v0.2.6](docs/release-0.2.6-validation.md) · [Earlier record v0.2.4](docs/release-0.2.4-validation.md)
