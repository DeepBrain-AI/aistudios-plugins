---
name: aistudios-video
description: Make an AI avatar video, dub a video, or generate images and clips with the AI STUDIOS connector, following the estimate-then-confirm flow for anything that uses credits.
---

# AI STUDIOS video workflow

Use the `aistudios` MCP tools. Anything that uses credits follows the same three steps.

1. **Draft**: build what the user asked for without spending credits, for example `create_project` from a script, or `create_video_from_content` with `render: false` for a URL or document. Show the user the editor link when one is returned.
2. **Estimate and confirm**: call `estimate_cost` with the exact arguments you will use. Tell the user the credits, the wallet, and the balance after. Ask before going on. A quote is valid for 5 minutes. If it expires, estimate again.
3. **Run and follow**: call the paid tool with the `quote_id` and a new `idempotency_key`, then poll `get_job` at the suggested interval until it finishes. Share the result link and its expiry.

Rules:
- Never run a paid tool without a `quote_id` the user agreed to. If the user asks to skip the estimate, explain that it is required.
- Avatars and cloned voices of a real person need a consent request (`create_avatar_consent`) that the account holder confirms. Celebrity photos are rejected.
- On `plan_required`, `insufficient_credits` or `daily_limit_exceeded`, tell the user what happened and share the link in the error. Do not retry automatically.
- Use `get_account` when you need the plan, the remaining daily limit, or the workspace.
