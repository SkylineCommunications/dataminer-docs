---
name: add-rn
description: 'Use when asked to Add RN followed by any release note ID. Retrieve the RN from SkylineApi, check version-specific soft-launch exclusions, and publish it in the correct release-note files.'
argument-hint: 'Release note ID'
---

# Add a release note

1. Use the release note ID from the request. Ask for it only if it was not supplied.

1. Retrieve the release note by ID from SkylineApi through the Collaboration MCP Server. Discover the release-note retrieval tool if necessary. If retrieval fails or the server is unavailable, report the problem, provide the setup instructions below, and stop rather than inventing content.

1. Check if the release note is linked to one of the soft-launch options listed on the page `/dataminer/Reference/Soft-launch_options/Overview_of_Soft_Launch_Options.md`. Make sure to check the release version.

1. If it is linked to one of the soft-launch options, continue to the next step, but add the following HTML code to the title of the release note:

   ```html
   <span style="display: inline-block; vertical-align: middle; background-color: #d4a017; border: 1px solid #b38600; color: #1a1a1a; padding: 0.1em 0.4em; border-radius: 0.2em; font-size: 0.75em;">Preview</span>
   ```

1. Document the release note in the correct Markdown file(s) under `release-notes`.

   - Read `.github/instructions/release-notes-writing.instructions.md` and the applicable repository instructions before editing.
   - Use the retrieved product/component, release versions, and category to select every applicable file and section. Inspect nearby entries and previous releases for the correct format. Do not guess missing versions or destinations; ask if they cannot be determined.
   - Search for the RN ID first to avoid duplicate entries. Preserve unrelated release notes and metadata.
   - If a required release file does not exist, ask for the missing release-cycle details or confirmation before creating it. Use [new-files-for-release](../new-files-for-release/SKILL.md) when a full release-cycle scaffold is requested.
   - If the release note is linked to a soft-launch option, add an "important" note to the release note content indicating that it is a preview feature. This note should mention the exact soft-launch option to be enabled, and refer to the list of soft-launch options.

     Example:

     ```markdown
     > [!IMPORTANT]
     > At present, the Edge Nodes feature is only available in preview, if the [DataAPI](xref:Overview_of_Soft_Launch_Options#dataapi) soft-launch option is enabled. For more information, see [Soft-launch options](xref:SoftLaunchOptions).
     ```

1. Verify the RN ID, category, version coverage, and formatting in every changed file. Summarize the files updated or explain why no change was needed.

## Collaboration MCP setup

This server is available only to Skyline employees.

1. In VS Code, press Ctrl+Shift+P and select *MCP: List Servers*.
1. If the server is not listed, select *+ Add Server*, then *HTTP*.
1. Enter `https://collaboration-mcp-server.thankfulsea-26bd4902.westeurope.azurecontainerapps.io/mcp` and select *Global*.
