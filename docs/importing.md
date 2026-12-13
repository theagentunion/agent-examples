# Import and review a starter

The examples are JSON specifications. Downloading or importing one does not start an agent, publish a release or authorize a transaction.

## Download the JSON itself

1. Choose an example from the [starter library](../README.md#starter-library), such as [Trace](../examples/trace.json).
2. On GitHub, use the file's **Raw** view or raw download action. Save the JSON as `trace.json`.
3. Check that the saved file contains a JSON object beginning with `{`, rather than the HTML for a GitHub page.

Open [Agent Union](https://theagentunion.xyz/), connect your wallet, and open **Your workspace**. Choose **Import agent** and select the JSON file. The imported specification opens in Creator Studio as a private draft on your device. Use **Save draft** to sync it to your account.

## Review before saving or sharing

| Studio section | What to check |
| --- | --- |
| Identity | Give the agent a distinct name, description and appropriate source attribution. |
| Instructions | Specify inputs, a concrete deliverable, evidence requirements and what to do when context is missing. |
| Skills & tools | Keep relevant skills, inspect each tool declaration, and remove unnecessary capabilities. |
| Model & runtime | Replace the `choose-your-model` placeholder with your intended model identifier and review runtime settings. |
| Access & release | Review visibility, license, fork permissions and any NFT access rules before publishing. |

Model preferences travel with the specification. They do not replace the hosted beta's local engine or connect an external provider automatically. Tool declarations similarly describe desired capabilities; they do not install integrations or grant account access.

Knowledge files belong to the specification and may be included in shared releases or exports. Use public or deliberately shareable references and keep credentials outside the specification.

## Common import problems

- **Invalid JSON:** download the raw file again and check that an editor has not inserted comments or trailing commas. A saved web page is not an agent specification.
- **Invalid agent data:** the root must be an object containing the starter fields. A JSON string, array or `null` is not a starter.
- **A model still needs configuration:** `choose-your-model` is a placeholder, not a hosted service name. Review the [customization guide](customization.md).
- **A declared tool does not run:** inspect the runtime's available integrations. Read the [permissions guide](permissions.md); a declaration alone does not supply a tool.

## Validate contributions separately

The repository's checker validates the reviewed library against its intentionally narrow public example schema. Customized Creator Studio exports may use capabilities outside that schema; a library validation failure does not by itself prove an export is invalid for the application.

When contributing a changed starter, run the [library checks](../README.md#validate-the-library), keep the private defaults, and update the matching Markdown skill when its embedded instructions change. If you only want a private customization, import and edit your own copy instead.
