# Add Trae AI Agent Support to Spec Kit

This plan outlines the steps to integrate Trae AI agent support into the Spec Kit ecosystem, enabling full support across the CLI, context update scripts, release automation, and documentation.

## 1. CLI & Configuration Updates

### `src/specify_cli/__init__.py`
- Add `trae` to `AGENT_CONFIG` dictionary:
  ```python
  "trae": {
      "name": "Trae",
      "folder": ".trae/",
      "install_url": None,  # IDE-based
      "requires_cli": False,
  },
  ```
- Update `init` command's `--ai` option help text to include `trae`.

## 2. Core Scripts Updates

### `scripts/bash/update-agent-context.sh`
- Add `TRAE_FILE="$REPO_ROOT/.trae/rules/specify-rules.md"`.
- Update `update_specific_agent` to handle `trae`.
- Update `update_all_existing_agents` to check for and update `TRAE_FILE`.
- Update usage and error messages to include `trae`.

### `scripts/powershell/update-agent-context.ps1`
- Add `$TRAE_FILE = Join-Path $REPO_ROOT '.trae/rules/specify-rules.md'`.
- Update `Update-SpecificAgent` to handle `trae`.
- Update `Update-AllExistingAgents` to check for and update `TRAE_FILE`.
- Update usage and error messages to include `trae`.

## 3. Release Automation Updates

### `.github/workflows/scripts/create-release-packages.sh`
- Add `trae` to `ALL_AGENTS` array.
- Add `trae` case to `build_variant` function:
  - Create directory `.trae/rules`.
  - Generate commands using `generate_commands trae md "\$ARGUMENTS" "$base_dir/.trae/rules" "$script"`.

### `.github/workflows/scripts/create-release-packages.ps1`
- Add `trae` to `$AllAgents` array.
- Add `trae` case to `Build-Variant` function:
  - Create directory `.trae/rules`.
  - Generate commands using `Generate-Commands -Agent 'trae' -Extension 'md' -ArgFormat '$ARGUMENTS' -OutputDir $cmdDir -ScriptVariant $Script`.

### `.github/workflows/scripts/create-github-release.sh`
- Add `spec-kit-template-trae-sh-"$VERSION".zip` and `spec-kit-template-trae-ps-"$VERSION".zip` to the `gh release create` command.

## 4. Documentation Updates

### `AGENTS.md`
- Add Trae to the "Current Supported Agents" table:
  - Directory: `.trae/rules/`
  - Format: Markdown
  - CLI Tool: N/A (IDE-based)
  - Description: Trae IDE
- Add Trae to "IDE-Based Agents" section.

### `README.md`
- Add Trae to the "Supported AI Agents" table with a link to its website (assuming `https://trae.ai` or similar, will verify).
- Update `specify init` examples or arguments list if explicitly listed.

## 5. Verification
- Create a new branch `feat/add-trae-support`.
- Apply all changes.
- Verify `specify init --ai trae` logic (by simulating the CLI logic or running unit tests if available).
- Verify context update scripts by running them (mocking the environment).
