# Hyper3D Rodin for Google Antigravity

Create a 3D asset from a description or reference images, make a low-poly mesh with PolyGen, split a model into parts with BANG, or rig a character. The plugin connects Antigravity to the hosted [Hyper3D Rodin MCP service](https://docs.hyper3d.ai/en/get-started/use-mcp).

## Connect

You need Google Antigravity, internet access and a Hyper3D account with permission to use the intended workspace. Generation and processing use workspace credits.

1. Clone this repository or download and extract the ZIP from GitHub. In the directory containing `plugin.json`, run `agy plugin validate --strict .` and then `agy plugin install .`.
2. Open the installed plugin in Antigravity. Check that Hyper3D Rodin is enabled and connect to the Rodin MCP server. The server may appear as `hyper3d_rodin`.
3. Sign in to Hyper3D in your browser, select the intended workspace and authorize access. Return to Antigravity. Keep passwords, tokens and API keys out of chat and configuration files.
4. Start a conversation and try the read-only check below.

## Check the connection without spending credits

> Use Hyper3D to list the available animation preset categories.

The assistant should call `rodin_list_animation_catalog` without a category filter and list the category names from the response. This check does not create a model or consume credits.

## Try a production task

> Prepare one GLB model of a ceramic teapot with Hyper3D. Show me the parameters and credit cost first. Wait for my confirmation before submitting. Give me the generation ID once submitted.

> Check the status of my existing Hyper3D job using the ID I provide. Retrieve its download link when ready. Do not create a new job.

## Credits, deletion and data

This package includes an agent rule requiring explicit approval before generation, Agentic generation, rigging, part splitting, low-poly processing or upload deletion. Check the target, settings, workspace and expected credits before confirming. Verify upload IDs carefully before deletion. The rule guides the agent and does not enforce a server-side spending limit.

The client connects to `https://api.hyper3d.com/api/mcp` over HTTPS. Hyper3D processes prompts, selected reference media and model identifiers you submit. Only share inputs you have permission to use. Treat asset links as private.

## Troubleshooting

- Missing tools or repeated sign-in prompts? Check the account and workspace, reconnect in Antigravity and start a new conversation. If reporting an issue, include the client version and sanitized error, omitting credentials and private links.
- A job timed out? Check the existing generation ID before considering another submission. Duplicate submissions may incur additional charges.
- For help, see [Hyper3D MCP documentation](https://docs.hyper3d.ai/en/get-started/use-mcp) and the [Antigravity plugin guide](https://antigravity.google/docs/build-plugins/).

## License

The plugin package is available under the [MIT License](LICENSE). Hyper3D service access and workspace credits are separate.
