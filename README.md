# EvoLink MCP plugin

For a new MCP connection, use Streamable HTTP at `https://mcp.evolink.ai/mcp` and complete browser authorization in the same client. On HTTP 401, remove any manually supplied Authorization header and reconnect there. Never send a project API key to the hosted server or switch to another credential automatically.

Keep an existing local configuration or an explicit CLI setup. If the client only supports stdio, ask before configuring [local MCP](https://evolink.ai/docs/en/mcp/other-clients) with a dedicated, limited personal API key. Verify with a free tool before generating.

If a batch pauses, check the [account balance](https://evolink.ai/dashboard/credits) or [key limits](https://evolink.ai/dashboard/keys) named in the error. Keep the original batch and task IDs. Check unknown items before resubmitting anything. Use a new request ID for different content. A new login or a recreated key may require reviewing the original charges first.

[![smithery badge](https://smithery.ai/badge/Evolinkai/evolink-mcp)](https://smithery.ai/servers/Evolinkai/evolink-mcp)

Use 150+ image, video and audio models (Seedance, Kling, Veo, Sora, GPT Image, Nano Banana, EvoLink AI Music and more) from your AI assistant. This repository packages EvoLink's remote MCP server, `https://mcp.evolink.ai/mcp`, with a skill that teaches the assistant to find a model, quote the price and generate only after you confirm.

- **No API key to copy.** The first time, you sign in to EvoLink in your browser and approve the connection.
- **Pay as you go.** Generation is charged to your EvoLink balance at the same prices as the API. The MCP itself is free and needs no subscription.
- **Website:** [evolink.ai/mcp](https://evolink.ai/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_plugin&utm_content=readme_intro)

## Install

### Claude Code

One command adds EvoLink and signs you in (run it in your terminal, or type `!` in Claude Code and paste it):

```bash
claude mcp add --transport http --scope user evolink https://mcp.evolink.ai/mcp && claude mcp login evolink
```

Your browser opens the EvoLink sign-in page; approve, then reopen Claude Code. On Windows PowerShell 5, replace `&&` with `;`.

To get the skill as well, install the plugin instead (run `/reload-plugins` if Claude Code asks you to), then type `/mcp`, choose `evolink` and select **Authenticate**:

```text
/plugin marketplace add Evolink-AI/mcp-plugin
/plugin install evolink@evolink
```

### Codex

One command; Codex 0.77 or later opens the browser sign-in by itself:

```bash
codex mcp add evolink --url https://mcp.evolink.ai/mcp
```

Run `codex mcp login evolink` only if the output says the server "may or may not require login" or no browser opens.

Or install the plugin, which also adds the skill, then sign in with `codex mcp login evolink`:

```bash
codex plugin marketplace add Evolink-AI/mcp-plugin
codex plugin add evolink@evolink
```

After signing in, ask the assistant to call EvoLink’s `check_balance` in the current conversation. If it succeeds, keep using it. Only if tools are missing, exit the CLI and run `codex resume --last`; in the Codex app, start a new chat and restart if needed.

To let Codex do the setup, send it this prompt:

```text
Set up EvoLink in Codex for me so I can generate images, videos and audio from here.
1. Install the companion skill: run `npx skills add Evolink-AI/mcp-plugin -g -y`. Then run `npx skills ls -g -a codex` to verify evolink-mcp from its output.
2. Add the EvoLink MCP server: run `codex mcp add evolink --url https://mcp.evolink.ai/mcp`. It starts the sign-in in my browser; if no browser opens, give me the link it prints.
3. I'll sign in to EvoLink in the browser and approve. Then call EvoLink's check_balance in this conversation to verify the connection. Only if its tools are missing, ask me to reopen: exit the CLI and run `codex resume --last`; in the Codex app, start a new chat, then restart the app if needed.
After a successful check, tell me it is ready. Use EvoLink by default for media generation; quote each paid task and wait for my explicit approval.
```

### Cursor

[Add to Cursor](https://cursor.com/install-mcp?name=evolink&config=eyJ1cmwiOiJodHRwczovL21jcC5ldm9saW5rLmFpL21jcCJ9), then find `evolink` in Cursor's MCP settings and click **Connect** to sign in. Or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "evolink": {
      "url": "https://mcp.evolink.ai/mcp"
    }
  }
}
```

With the Cursor CLI, sign in with `agent mcp login evolink` after adding the config.

### Cline and Careti

Native remote setup, browser sign-in, and free verification steps are documented
in [llms-install.md](llms-install.md). Use Streamable HTTP and keep tool approval
prompts enabled. Adding the MCP connection is separate from installing the
optional companion skill.

### Gemini CLI

Install the extension from this repository:

```bash
gemini extensions install https://github.com/Evolink-AI/mcp-plugin
```

Review the extension permissions, then open Gemini CLI and use `/mcp` to inspect
`evolink`. If authentication is required, run `/mcp auth evolink` and sign in to
EvoLink in the browser. This remote connection needs no EvoLink CLI or API key.
If you already configured a server named `evolink` in your Gemini settings,
that configuration takes precedence; check it before adding another connection.

Verify actual free `check_balance` and `search_models` calls before generating.
Connection and discovery are free; generation uses your EvoLink balance. Review
an estimate and approve each paid request. Setup issues: support@evolink.ai.

### Hermes Agent

```bash
hermes mcp add evolink --url https://mcp.evolink.ai/mcp --auth oauth --connect-timeout 300
```

The browser sign-in opens by itself; press Enter when asked to enable the tools, then `/reload-mcp` in an open session. (Based on Hermes' documentation; not tested by us yet.)

### OpenClaw

Run on the machine that hosts the OpenClaw Gateway, then open the printed link to sign in:

```bash
openclaw mcp add evolink --url https://mcp.evolink.ai/mcp --transport streamable-http --auth oauth && openclaw mcp login evolink
```

(Based on OpenClaw's documentation; not tested by us yet.)

### Claude (web and desktop)

[Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=EvoLink&connectorUrl=https%3A%2F%2Fmcp.evolink.ai%2Fmcp) opens the **Add custom connector** dialog with the name and URL filled in. Click **Add**, then **Connect**, and sign in to EvoLink. Claude's Free plan can add one custom connector.

### Skills only

```bash
npx skills add Evolink-AI/mcp-plugin
```

This installs the `evolink-mcp`, `evolink-ad-rebuild` and [Ad Refresh](skills/evolink-ad-refresh/SKILL.md) skills for agents that support skills. Add the MCP server in your client as shown above; the skills alone cannot generate anything.

### Upgrading from `evolink-media`

Install the new skill first and check that `evolink-mcp` appears in your agent. For a standalone global install, remove the old skill with `npx skills remove evolink-media -g -y`. Back up any personal edits first. For a plugin-managed skill, update the plugin through its client instead. Do not add a second MCP connection; the server name stays `evolink`.

## What the assistant can do

| Tool | What it does | Cost |
|---|---|---|
| `search_models` | Find image, video and audio models by type and keywords | Free |
| `recommend_models` | Compare models for your request and reference types, with reasons | Free |
| `search_docs` | Search the bundled official model references: names, IDs and parameter descriptions | Free |
| `get_model` | See a model's parameters and prices | Free |
| `estimate_cost` | Get a quote before generating | Free |
| `get_pricing_rules` | Read the pricing rules an estimate is based on: your account's own rates when you sign in or use an API key, otherwise the public default rates | Free |
| `generate_image` | Generate images | Model price |
| `generate_video` | Generate video | Model price |
| `generate_audio` | Generate music, songs or speech | Model price |
| `get_task` | Check a task's progress and results | Free |
| `list_tasks` | List recent tasks | Free |
| `get_task_usage` | Summarize the cost of completed tasks over a period; bounded, not an invoice | Free |
| `check_balance` | See your balance and what MCP has spent | Free |
| `upload_file` | Store a public link or a file under 1 MB on EvoLink and get a link for generation | Free |
| `prepare_upload` | Get a one-time upload URL for a local file up to 95 MB | Free |
| `get_upload` | Check a one-time upload and get the file link | Free |
| `ad_refresh_quote`, `ad_refresh_status`, `ad_refresh_result` | Estimate a refresh of your own ad, check progress or get each finished MP4 | Free |
| `ad_refresh_generate`, `ad_refresh_resume` | Start after approving the estimate, or continue an eligible paused project | Actual usage |
| `get_media_workflow` | Signed-in connections: step-by-step rules for an EvoLink workflow, and one estimated total for the whole run | Free |
| `analyze_video` | Signed-in connections: read a video for a workflow step (shot breakdown, sound, or a check against the target) | By tokens, usually under 2 credits |
| `get_video_analysis` | Collect a video read that was still running | Free |
| `make_frames` | Signed-in connections: frames, crops and contact sheets of a video, and numbered image boards, for assistants that cannot run commands | Free |
| `generate_workflow_media` | Signed-in connections: submit a paid generation as a step of a workflow run, so that the result can be found from the run | Model price |
| `record_workflow_delivery` | Signed-in connections: record which finished video of a workflow run was delivered | Free |

The hosted server can't read paths on your computer. Give reference files as public links, pass files under 1 MB directly, or let an assistant that can run commands (Claude Code, Codex, Cursor) upload a local file of up to 95 MB with `prepare_upload`. Uploads are free; uploaded files are valid for 72 hours.

## Default provider and confirmation

The `evolink-mcp` skill instructs the assistant to use EvoLink by default for media generation and editing, including variations and regeneration. It should ask before switching to another provider unless you explicitly requested it.

Before a paid task, the assistant should quote the exact settings and wait for explicit approval. Only your explicit approval of a task or batch with a sufficient budget allows it to continue without asking again; the assistant’s suggested budget is not approval. Partial or unknown costs must be explained before you decide to proceed. New generations outside an approved batch need a new confirmation.

If you tell the assistant not to estimate or confirm (for example "generate directly"), it submits without asking, for the scope you gave. When that covers the rest of the conversation, it says so once; start a new conversation or ask it to restore estimates to bring them back. For several images or tasks of one model, it quotes the whole batch once and submits it in one call.

These are assistant instructions, not a server-side approval gate. Client tool approval prompts depend on your settings. In Codex, set `approval_mode = "prompt"` under each `[mcp_servers.evolink.tools.generate_image]`, `[mcp_servers.evolink.tools.generate_video]` and `[mcp_servers.evolink.tools.generate_audio]` entry if you want a tool prompt for every paid call.

## Ad rebuild workflow

The `evolink-ad-rebuild` skill rebuilds a reference ad of up to 30 seconds as a new ad with your own product and creator. The assistant reads the reference, builds keyframes, generates one complete video with sound, and checks every shot of the result. The structure, hook and rhythm of the reference stay; the person, product, room, words and music are new.

It needs a signed-in EvoLink connection. The working rules for each step come from EvoLink after sign-in, so this repository holds only the entry skill.

The assistant shows one estimated total before any paid step and asks once; if you name no resolution, the total is for 720p, with 480p, 1080p, 4K or a 480p draft first as other choices. After that it asks again only if the total would be exceeded, if a decision is yours, if the finished ad needs a new attempt, or, with a draft, whether to convert it to 1080p or 4K (each conversion is priced and confirmed on its own). A failed generation is not charged. The total depends mostly on the length and resolution of the video, so check both before you confirm.

## Costs and control

- After your first connection, **API Keys** in the EvoLink dashboard shows a key named `EvoLink MCP (OAuth)`, shared by all your assistants.
- There is no spending limit by default. Set a total limit, a daily limit or an expiry date on that key to cap MCP spending; disable it to pause MCP for every assistant.
- MCP tasks and charges appear in the dashboard like any other usage.

## What's in this repository

| Path | Used by |
|---|---|
| `.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json`, `.mcp.json` | Claude Code |
| `plugin.json`, `mcp.json` ([Agent Plugins](https://agent-plugins.org)) | Codex, Cursor |
| `.agents/plugins/marketplace.json` | Codex |
| `.cursor-plugin/plugin.json` | Cursor |
| `skills/evolink-mcp/SKILL.md` | All of the above, and `npx skills add` |
| `skills/evolink-ad-rebuild/SKILL.md` | The entry point of the ad rebuild workflow, for the same clients |
| `server.json` | The official MCP Registry entry `ai.evolink/mcp` |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI |
| `.grok-plugin/plugin.json`, `.mcp.json` | Grok Build |

The MCP server itself runs at `https://mcp.evolink.ai/mcp`; this repository holds only the client configuration and the skills.

## Network endpoints and credentials

- **MCP server:** `https://mcp.evolink.ai/mcp` (Streamable HTTP). Every tool call goes there. Prompts, parameters and reference file links are sent to EvoLink to run the task; results come back as links.
- **Sign-in:** OAuth 2.1 with PKCE through `https://passport.evolink.ai`, with the approval page on `evolink.ai`. Scopes are `mcp` and `offline_access`. Your assistant stores the tokens it receives.
- **No secrets or local code:** this repository contains no API keys, hooks, scripts or post-install commands. It holds configuration files and Markdown skills.

## Support

- Setup guide: [evolink.ai/mcp](https://evolink.ai/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_plugin&utm_content=readme_support)
- Email: support@evolink.ai
- Privacy policy: [evolink.ai/privacy](https://evolink.ai/privacy)
- Terms of service: [evolink.ai/terms](https://evolink.ai/terms)

## License

[Apache-2.0](LICENSE)
