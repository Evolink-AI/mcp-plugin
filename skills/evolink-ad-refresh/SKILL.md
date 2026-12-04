---
name: evolink-ad-refresh
description: Give an ad the user owns a new hook while keeping its original footage and optionally replacing its ending with a text card. Use for refreshing an existing product ad with one to three versions through signed-in EvoLink MCP.
---

# EvoLink Ad Refresh

Use a signed-in EvoLink connection. If the hosted tools are missing, ask the user to connect their account. Read the Ad Refresh guide with `get_media_workflow` (`workflow: "ad-refresh"`). A rules lookup and a quote are free.

1. Ask for the user's own ad and one to three clear product photos. Offer a new opening alone or an opening plus an end card. Collect the exact end card text for the second option.
2. Upload the files, then use `ad_refresh_quote`. Show the estimate and expiry, including the quote’s explanation of what happens if a hook fails. Wait for the user to say **Generate** before calling `ad_refresh_generate` with the quoted amount.
3. Keep the project ID and the confirmation's request ID. Check progress with `ad_refresh_status`. Use the same identifiers after a lost response. For a funding pause use `ad_refresh_resume` after the issue is resolved. Show any replacement estimate and get approval before spending against it.
4. Use `ad_refresh_result` to deliver the MP4s, their download deadlines, the kept footage and any old offers the user should check. Keep the returned version numbers and the tool’s line for each unsuccessful version. If the whole project failed, show its single failure summary and public error code. For each hook_clips entry, relay the reason from failed_stage and its separate download instructions, even when every finished version failed or expired. Show the hook link and deadline when available. With an expired link, give its original deadline and task ID. If it never had a link, give the task ID and the same-account dashboard lookup. Relay the tool’s charge line and any pending amount. Both completed and failed end polling. Offer continuation only for an eligible pause. When its deadline has passed, use the returned expiry explanation.

For a remake based on the structure of another ad, use the Ad Rebuild skill.
