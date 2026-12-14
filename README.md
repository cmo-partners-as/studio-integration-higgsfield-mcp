# Higgsfield MCP for AI product videos

A guide, not a program: how to connect the official Higgsfield MCP server to an AI agent (Claude, Claude Code, Cursor), and a tested workflow for short product ad videos (storyboard frame, check, video) with costs and pitfalls.

Part of the CMO Studio integrations catalog. MIT licensed.

Higgsfield documents no public HTTP API for this, only the MCP server and a command line tool, so this repository has no code. The value is in the exact setup and in the workflow that saves credits. The agent-facing version of the workflow is in [AGENTS.md](AGENTS.md).

## When to use it

You want 5 to 15 second vertical videos (Reels, Stories, Meta ads) with a person and your real product in the frame, made by an agent you talk to, and you want to avoid paying for bad generations.

## Connect it

The server address is `https://mcp.higgsfield.ai/mcp`. You sign in with your Higgsfield account; no API key is involved. A paid Higgsfield plan is required.

**Claude (claude.ai and Claude Desktop)**, from Higgsfield's help center:
1. Settings > Connectors > Add custom connector.
2. Name: Higgsfield. URL: `https://mcp.higgsfield.ai/mcp`.
3. Connect, then sign in and approve in the Higgsfield window.

**Claude Code** (and OpenClaw, Hermes, Codex, Cursor terminal workflows), Higgsfield's documented way is its command line tool plus skills:

```bash
npm install -g @higgsfield/cli
higgsfield auth login
npx skills add higgsfield-ai/skills
```

(Higgsfield's help center spells the first line `npm i -g @higgsfield/cli`.) Update later with `npm install -g @higgsfield/cli@latest` and `npx skills add higgsfield-ai/skills`.

**Cursor**: Customize > Marketplace, find Higgsfield, Add, sign in.

**ChatGPT**: use the official Higgsfield plugin from the Plugins Directory, or higgsfield.ai/mcp.

**Any other MCP client**: enter `https://mcp.higgsfield.ai/mcp` in its MCP or connector settings and complete the sign-in. Higgsfield publishes no JSON snippet for this. As a generic starting point, many clients (for example Claude Code's project `.mcp.json`) accept a remote server like this; this is the client's format, not Higgsfield's:

```json
{
  "mcpServers": {
    "higgsfield": { "type": "http", "url": "https://mcp.higgsfield.ai/mcp" }
  }
}
```

Claude Code can also add a remote server with `claude mcp add --transport http higgsfield https://mcp.higgsfield.ai/mcp` and sign in with `/mcp`. Higgsfield's own help page does not mention this command, so if it fails use the command line tool route above.

**Check it works:** start a new conversation and ask "Use Higgsfield to show my selected workspace and current credit balance." If the agent answers without calling a Higgsfield tool, the connection is not active: reconnect.

## The workflow in one picture

```
brief (one sentence)
  -> product photos (3 to 5, sharp, neutral background)
  -> storyboard sheet (4 vertical frames on one wide image)
  -> clean-up pass (realistic skin and light, same layout)
  -> LOOK at it: product right? physics right? no text, no extra hands?
  -> cheap draft video (480p)
  -> look at the whole clip
  -> final video (720p) from the draft
  -> edit: trim, end card, subtitles, music
```

Why pictures first: a mistake costs a few credits on an image and 70 or more on a video. Our first video without a storyboard showed glowing embers where the product (a closed stove-like object) should have been, in the last 3 seconds. Frames would have caught it.

## Cost notes (our measurements, late 2026, check current prices)

- One 10 second, 720p, silent, reference-based video on the Seedance 2.5 model cost 70 credits and took about 6 to 7 minutes. Drafts at 480p are cheaper; failed or blocked generations were refunded.
- Images (a storyboard sheet, a clean-up pass) cost a few credits each.
- Through the MCP, generations spend the credits of the workspace you selected for the connection (Higgsfield's help center says so). In our tests an "Unlimited" benefit that works on the website did not apply to MCP generations. Ask for the price before every generation.
- A budget you tell the agent is an instruction, not a hard limit. Admins can set real limits per member in Higgsfield.
- Higgsfield's help center advice after an "MCP HTTP exchange failed" error: check whether the job was created before you submit again, or you may pay twice.

## Pitfalls we hit

- Numbered image references (`@Image1`) can shift when you also pass a start or end frame, because those count too. Describe each reference in words and fix clothing explicitly ("beige robe, never green").
- Editing a finished video with edit tools gave poor results over several rounds. Generating again from approved frames was better.
- Products with soft fabric deform: say how the material behaves and give a real photo of it worn.
- Text on props comes out as random letters. Add text, price and call to action in editing.
- Mirrors and reflections create extra hands and extra people. Forbid them.
- The model's own voice was more natural than a separately generated one, with matching lips. A one-pass loudness filter pulled quiet pauses up into noise; use two passes.
- Keep logos, subtitles and call-to-action inside the safe area of a 1080 x 1920 frame: 270 px free at the top, 670 px at the bottom, 90 px on each side, and nothing important right of x 920 between y 1150 and 1600 (the like and share buttons).
- Real people: only an adult you generated, or a person who gave written consent. Meta may label ads with photorealistic AI people as AI.

## Deploy on CMO Studio

This is a guide, not a web app, so it has no Deploy button. Browse the template gallery at https://studio.cmopartners.co/templates/ . To use the workflow with CMO Studio, connect Higgsfield to your agent as above, let the agent keep the finished clips in a Storage bucket of your project, and serve them from your site or ads.

## For AI agents

- Read [AGENTS.md](AGENTS.md): the exact step order, the tool names we used, the prompt template in `prompts/clip-prompt-template.md` and the checks before you spend credits.
- Files to adapt: `AGENTS.md` (copy it into your agent's instructions or skills folder) and `prompts/clip-prompt-template.md`.
- No environment variables: sign-in happens in the browser. If a tool asks for a secret, stop and ask the person. In CMO Studio, any key for your own backend is set with `request_env_values`, never pasted into the chat.
- Pitfalls: see above. The most important: always quote the price and wait for a yes before a paid generation.

## Docs this guide is written from

- Connect Higgsfield to an AI agent: https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent
- MCP, CLI and plugins (setup per client, credits via MCP, limits, security notes): https://higgsfield.ai/enterprise-help-center/platform/integrations
- The product page with the server address and the list of capabilities: https://higgsfield.ai/mcp

## Credit

Built by CMO Partners. **Used in:** [Badstueshop](https://badstueshop.no/).
